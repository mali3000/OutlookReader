# Cloud & Backend Architecture Mockup — Privacy-First, Sensory-Safe

> Design mockup (not wired into the web app). Swift snippets are illustrative and target iOS 17+ / SwiftData.

## 0. Recommendation (one decision)

**Hybrid, behind protocols:**

| Concern | Backend | Why |
|---|---|---|
| Personal data (profile, settings, journal, local cache sync) | **CloudKit private DB** | Zero-server, user-owned, Apple-grade privacy |
| Safe Person link | **CloudKit `CKShare`** (+ E2E key exchange) | Native sharing, revocable by the owner |
| Group chat, presence, slow-mode, community feed, moderation, APNs rules | **Supabase** (Postgres + Realtime + Edge Functions) | CloudKit has no server-side logic: slow-mode, quiet-mode push suppression and report queues *need* it |
| SwiftUI `#Preview` / tests | **Mock** | Always offline |

All three sit behind `ChatRepository`, `CommunityRepository`, `SafePersonService`, `PresenceService`, `IdentityService`.

## 1. System Diagram

```mermaid
flowchart LR
  subgraph Device
    UI[SwiftUI Views] --> VM[ViewModels]
    VM --> REPO[Repository protocols]
    REPO --> SD[(SwiftData local store<br/>source of truth for UI)]
    REPO --> OUT[Outbox queue]
    KC[(Keychain: tokens, E2E keys)]
  end
  OUT -- TLS --> SB[Supabase API / Realtime]
  SD <-- CloudKit sync --> CK[(CloudKit private DB + CKShare)]
  SB --> PG[(Postgres + RLS)]
  SB --> EF[Edge Functions: slow-mode, push gate, moderation]
  EF --> APNS[APNs]
  APNS --> Device
```

**Write path (offline-first):** UI → SwiftData (instant, `syncState = .pending`) → Outbox → server → ack flips to `.synced`. UI never waits on the network.

## 2. Data Schema

### 2.1 SwiftData `@Model`s

```swift
import SwiftData
import Foundation

enum SyncState: String, Codable { case pending, synced, failed }

enum PresenceState: String, Codable, CaseIterable {
    case listeningOnly = "listening_only"
    case textOnly      = "text_only"
    case openToTalk    = "open_to_talk"
    case quietMode     = "quiet_mode"      // stepped back
}

enum AvatarStyle: Codable, Equatable {
    case symbol(name: String, tintHex: String)   // SF Symbol badge
    case initials(String, tintHex: String)       // soft color initials
}                                                // never a photo

@Model final class UserProfile {
    @Attribute(.unique) var id: UUID
    var displayName: String            // pseudonym; never required to be real
    var avatar: AvatarStyle
    var presence: PresenceState
    var quietUntil: Date?              // optional auto-expiry of quiet mode
    var allowSafePersonBypass: Bool    // explicit opt-in, default false
    init(id: UUID = .init(), displayName: String, avatar: AvatarStyle,
         presence: PresenceState = .textOnly, quietUntil: Date? = nil,
         allowSafePersonBypass: Bool = false) {
        self.id = id; self.displayName = displayName; self.avatar = avatar
        self.presence = presence; self.quietUntil = quietUntil
        self.allowSafePersonBypass = allowSafePersonBypass
    }
}

@Model final class Room {
    @Attribute(.unique) var id: UUID
    var kind: String                   // "direct" | "group"
    var title: String
    var slowModeSeconds: Int           // 0 = off; enforced server-side
    @Relationship(deleteRule: .cascade) var messages: [Message] = []
    init(id: UUID = .init(), kind: String, title: String, slowModeSeconds: Int = 0) {
        self.id = id; self.kind = kind; self.title = title; self.slowModeSeconds = slowModeSeconds
    }
}

@Model final class Message {
    @Attribute(.unique) var id: UUID   // client-generated → idempotent retries
    var roomID: UUID
    var senderID: UUID
    var createdAt: Date
    var body: Data                     // plaintext (group) or E2E ciphertext (Safe Person DM)
    var isEncrypted: Bool
    var syncState: SyncState
    // Deliberately NO readAt / deliveredAt: no read receipts.
    init(id: UUID = .init(), roomID: UUID, senderID: UUID, body: Data,
         isEncrypted: Bool, createdAt: Date = .now, syncState: SyncState = .pending) {
        self.id = id; self.roomID = roomID; self.senderID = senderID; self.body = body
        self.isEncrypted = isEncrypted; self.createdAt = createdAt; self.syncState = syncState
    }
}

@Model final class SafePersonLink {
    @Attribute(.unique) var id: UUID
    var contactUserID: UUID
    var wrappedKey: Data               // symmetric key wrapped to contact's public key
    var shareRecordName: String?       // CKShare reference
    var createdAt: Date
    var revokedAt: Date?
    init(id: UUID = .init(), contactUserID: UUID, wrappedKey: Data,
         shareRecordName: String? = nil, createdAt: Date = .now, revokedAt: Date? = nil) {
        self.id = id; self.contactUserID = contactUserID; self.wrappedKey = wrappedKey
        self.shareRecordName = shareRecordName; self.createdAt = createdAt; self.revokedAt = revokedAt
    }
}

enum ContentWarning: String, Codable, CaseIterable {
    case selfHarm, grief, abuse, eatingDisorder, medical, panic, other
}

@Model final class Post {
    @Attribute(.unique) var id: UUID
    var authorID: UUID
    var createdAt: Date                // feed order = createdAt DESC, nothing else
    var body: String
    var warnings: [ContentWarning]
    var supportCount: Int              // aggregate only
    var isLocallyHidden: Bool          // instant, device-only
    init(id: UUID = .init(), authorID: UUID, body: String, warnings: [ContentWarning] = [],
         createdAt: Date = .now, supportCount: Int = 0, isLocallyHidden: Bool = false) {
        self.id = id; self.authorID = authorID; self.body = body; self.warnings = warnings
        self.createdAt = createdAt; self.supportCount = supportCount; self.isLocallyHidden = isLocallyHidden
    }
}

@Model final class BlockedUser {
    @Attribute(.unique) var userID: UUID
    var mutedOnly: Bool                // mute vs. block
    init(userID: UUID, mutedOnly: Bool) { self.userID = userID; self.mutedOnly = mutedOnly }
}
```

CloudKit note: SwiftData + CloudKit requires all attributes optional/defaulted and **no `.unique`**; keep uniqueness server-side (record name = UUID) and relax in the CloudKit-synced container.

### 2.2 Postgres equivalent (Supabase, RLS on everything)

```sql
create type presence_state as enum ('listening_only','text_only','open_to_talk','quiet_mode');

create table profiles (
  id uuid primary key references auth.users on delete cascade,
  display_name text not null check (char_length(display_name) between 2 and 32),
  avatar jsonb not null,                      -- {kind:'symbol'|'initials', ...}
  presence presence_state not null default 'text_only',
  quiet_until timestamptz,
  allow_safe_person_bypass boolean not null default false,
  apns_token_enc bytea                        -- encrypted at rest
);

create table rooms (
  id uuid primary key default gen_random_uuid(),
  kind text not null check (kind in ('direct','group')),
  title text not null,
  slow_mode_seconds int not null default 0 check (slow_mode_seconds between 0 and 3600)
);
create table room_members (
  room_id uuid references rooms on delete cascade,
  user_id uuid references profiles on delete cascade,
  muted boolean not null default false,
  last_post_at timestamptz,                   -- slow-mode bookkeeping, NOT shown to others
  primary key (room_id, user_id)
);

create table messages (
  id uuid primary key,                        -- client-generated (idempotent)
  room_id uuid not null references rooms on delete cascade,
  sender_id uuid not null references profiles,
  created_at timestamptz not null default now(),
  body bytea not null,                        -- ciphertext for direct/safe-person
  is_encrypted boolean not null
);                                            -- no read/delivered columns, by design
create index on messages (room_id, created_at desc);

create table safe_person_links (
  id uuid primary key default gen_random_uuid(),
  owner_id uuid not null references profiles,
  contact_id uuid not null references profiles,
  wrapped_key bytea not null,                 -- server never sees the plain key
  revoked_at timestamptz,
  unique (owner_id, contact_id)
);

create table posts (
  id uuid primary key,
  author_id uuid not null references profiles,
  created_at timestamptz not null default now(),
  body text not null,
  warnings text[] not null default '{}'
);
create index on posts (created_at desc, id desc);   -- keyset pagination

create table post_support (                   -- private; only the aggregate is exposed
  post_id uuid references posts on delete cascade,
  user_id uuid references profiles on delete cascade,
  primary key (post_id, user_id)
);
create view post_support_counts as
  select post_id, count(*) as n from post_support group by post_id;

create table user_blocks (blocker uuid references profiles, blocked uuid references profiles,
                          muted_only boolean not null default false, primary key (blocker, blocked));
create table reports (
  id uuid primary key default gen_random_uuid(),
  reporter uuid references profiles, target_post uuid references posts,
  target_user uuid references profiles, reason text, status text not null default 'open',
  created_at timestamptz default now()
);

-- Example RLS: members read only their rooms
alter table messages enable row level security;
create policy "members read" on messages for select
  using (exists (select 1 from room_members m where m.room_id = messages.room_id and m.user_id = auth.uid()));
create policy "sender writes" on messages for insert with check (sender_id = auth.uid());
```

Presence is **not** a table of timestamps: only the enum + optional `quiet_until`. No `last_seen`.

## 3. Protocols + Live + Mock

### 3.1 Protocols

```swift
protocol IdentityService {
    func signInWithApple() async throws -> UserProfile     // supports private relay email
    func updatePseudonym(_ name: String, avatar: AvatarStyle) async throws
    func deleteAccount() async throws                       // full erase, GDPR Art. 17
}

protocol PresenceService {
    func set(_ state: PresenceState, until: Date?) async throws
    func observe(roomID: UUID) -> AsyncStream<[UUID: PresenceState]>
}

protocol ChatRepository {
    func messages(in roomID: UUID) -> AsyncStream<[Message]>          // local-first stream
    func send(_ text: String, in roomID: UUID) async throws           // writes local, then outbox
    func slowModeRemaining(in roomID: UUID) async -> Duration?
}

protocol CommunityRepository {
    func feed(after cursor: Date?, limit: Int) async throws -> [Post] // chronological only
    func publish(_ body: String, warnings: [ContentWarning]) async throws
    func support(_ postID: UUID) async throws                         // private reaction
    func hideLocally(_ postID: UUID) async                            // instant, offline
    func mute(_ userID: UUID) async throws
    func block(_ userID: UUID) async throws
    func report(postID: UUID, reason: String) async throws
}

protocol SafePersonService {
    func invite(contactID: UUID) async throws -> SafePersonLink
    func revoke(_ linkID: UUID) async throws
    func sendCheckIn(_ template: CheckInTemplate) async throws
    func setBypassOptIn(_ enabled: Bool) async throws
}

enum CheckInTemplate: String, CaseIterable {
    case thinkingOfYou = "Thinking of you. No need to reply."
    case hereIfYouWant = "I'm here whenever you feel like talking."
    case smallWin      = "Hope today has one small good thing in it."
}
```

### 3.2 Live service (Supabase) — shape only

```swift
final class LiveChatRepository: ChatRepository {
    private let context: ModelContext
    private let client: SupabaseClient          // token lives in Keychain
    private let outbox: Outbox

    func send(_ text: String, in roomID: UUID) async throws {
        let key = try Keychain.roomKey(roomID)                       // E2E for direct/safe-person
        let msg = Message(roomID: roomID, senderID: Session.userID,
                          body: try Crypto.seal(Data(text.utf8), key: key), isEncrypted: true)
        context.insert(msg); try context.save()                      // 1. local first: UI updates now
        await outbox.enqueue(.sendMessage(msg.id))                   // 2. background upload, retry w/ backoff
    }

    func messages(in roomID: UUID) -> AsyncStream<[Message]> {
        // UI reads SwiftData only. Realtime subscription writes into SwiftData.
        realtime.subscribe(room: roomID) { [context] remote in
            // upsert by id; ignore echoes of own pending messages
        }
        return localStream(roomID)
    }
}
```

Server side the `send_message` Edge Function: authenticates → checks membership → **slow-mode** (`now() - last_post_at >= slow_mode_seconds`, else `429` with `retry_after`; client shows a calm "next message in 0:42", never an error toast) → inserts → enqueues push decision.

### 3.3 Mock service (previews, offline)

```swift
final class MockChatRepository: ChatRepository {
    private var store: [UUID: [Message]] = [:]
    func messages(in roomID: UUID) -> AsyncStream<[Message]> {
        AsyncStream { $0.yield(store[roomID] ?? Fixtures.messages(roomID)) }
    }
    func send(_ text: String, in roomID: UUID) async throws {
        try await Task.sleep(for: .milliseconds(150))               // feels real, never fails
        store[roomID, default: []].append(
            Message(roomID: roomID, senderID: Fixtures.me, body: Data(text.utf8),
                    isEncrypted: false, syncState: .synced))
    }
    func slowModeRemaining(in roomID: UUID) async -> Duration? { .seconds(30) }  // preview the calm UI
}

#Preview("Group room, slow mode") {
    ChatView(repo: MockChatRepository()).environment(\.presence, MockPresenceService())
}
```

DI via `@Environment` + one `AppEnvironment.live / .preview` factory; Xcode previews never touch the network.

## 4. Smart Push (server-side gate)

```mermaid
flowchart TD
  E[Event: message / reply / check-in] --> U{Recipient urgent?}
  U -- "Safe Person check-in AND recipient opted in" --> SEND[Send gentle push]
  U -- no --> Q{Recipient in quiet_mode<br/>or quiet_until in future?}
  Q -- yes --> SUPPRESS[Suppress. Store as silent badge-free inbox item]
  Q -- no --> M{Room muted / sender blocked?}
  M -- yes --> SUPPRESS
  M -- no --> R{Rate budget left today?}
  R -- no --> DIGEST[Fold into one calm daily digest]
  R -- yes --> SEND
```

Rules:
- **Bypass only** for `SafePersonLink` check-ins where `allow_safe_person_bypass = true` **and** link not revoked. Everything else respects Quiet Mode.
- Copy is fixed templates, no urgency words, no counts, no sender name in lock-screen text (`"A gentle note is waiting"`), `interruption-level: passive`.
- Payload carries **no message content**; app fetches and decrypts after opening (Notification Service Extension for Safe Person only if the user opts in).

## 5. Community Feed

- Keyset pagination: `where (created_at, id) < ($cursor, $id) order by created_at desc, id desc limit 30`. No ranking signal exists in the schema, so none can creep in.
- Server filters out authors the viewer blocked/muted. The client additionally hides warned tags the user chose to collapse.
- `supportCount` = aggregate view; **no per-user list, no leaderboards, no follower counts** exist as columns.
- Soft moderation: `hideLocally` (instant, device-only) → `report` (queue) → mod review → post `warnings` appended or removed; reporter never exposed to the author.

## 6. Privacy / Rate-Limit / Notification-Fatigue Risks

| # | Risk | Severity | Mitigation |
|---|---|---|---|
| 1 | Push text leaking therapy content on lock screen | **High** | Generic copy, no body in payload, `passive` interruption level |
| 2 | Crash/analytics SDK capturing chat payloads | **High** | No third-party analytics on message paths; redact `body` in logs (`Logger` privacy `.private`); crash reporter breadcrumbs allow-listed |
| 3 | Safe Person bypass abused → alarm fatigue | **High** | Opt-in only, templates only (no free text), max 1 bypass push per contact per 24 h, revocable instantly |
| 4 | Server can read "E2E" messages | Medium | Wrapped keys in `safe_person_links`; ciphertext only in `messages`; key rotation on revoke |
| 5 | Pseudonym linkable via Apple ID / private relay email | Medium | Store only Apple `sub`, never email; display name is independent |
| 6 | Slow-mode feels like punishment | Medium | Show a soft countdown, keep the draft; never an error state |
| 7 | Presence metadata (even enum) reveals vulnerability | Medium | Visible only to room members; `quiet_mode` shows as neutral "stepped back" |
| 8 | CloudKit sync conflicts / `.unique` unsupported | Medium | Client-generated UUIDs, last-writer-wins on mutable fields, append-only messages |
| 9 | Outbox retry storms on bad networks | Low | Exponential backoff + jitter, idempotent `id` |
| 10 | Report queue harassment (brigading) | Medium | Rate-limit reports per user, require reviewer before removal |
| 11 | Not a clinical service: HIPAA/GDPR scope | **High** | Needs DPIA, DPA with Supabase (EU region), data export + erase endpoints; get legal review before handling real health data. Crisis resources must be reachable offline |

## 7. Suggested Build Order

1. `IdentityService` + local SwiftData models + Mock repos (previews first). **[ca. 1 Tag]**
2. Outbox + `ChatRepository` Live against Supabase, slow-mode Edge Function. **[ca. 2–3 Tage]**
3. Presence + server-side push gate. **[ca. 2 Tage]**
4. Community feed + moderation. **[ca. 2 Tage]**
5. Safe Person E2E + CKShare. **[ca. 3 Tage]**
