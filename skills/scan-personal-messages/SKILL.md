---
name: scan-personal-messages
description: >-
  Scan local iMessage and WhatsApp conversations for unread or unreplied
  messages, read at least the last 10 messages of each thread for context,
  learn the user's texting voice from their own sent messages, and return
  structured decision points, reply recommendations, and natural draft replies.
  Use when the user asks to scan personal messages, check unreplied texts,
  invoke /scan-personal-messages or /scan_personal_messages, or triage iMessage
  and WhatsApp replies.
---

# Scan Personal Messages

## Objective

Perform a read-only scan of iMessage and WhatsApp (1:1 DMs and group chats) to find unread or unreplied conversations, pull full recent context, match the user's natural texting style, and present clear decision points, reply recommendations, and ready-to-send drafts.

**Never send, mark as read, or modify any message automatically.** Present recommendations and drafts for the user to approve or send.

## Data Sources (macOS, Read-Only)

Query the local SQLite databases in read-only mode (`sqlite3 -readonly` or Python `sqlite3` URI `mode=ro`). If macOS denies access due to Full Disk Access permissions, stop and report the exact permission error rather than guessing.

### 1. iMessage (`~/Library/Messages/chat.db`)

- **Core tables:** `chat`, `message`, `handle`, `chat_message_join`, `chat_handle_join`.
- **Timestamps:** `message.date` uses Apple Cocoa nanoseconds; convert to Unix epoch via `date / 1000000000 + 978307200`.
- **Message body fallback:** Recent macOS versions often leave `message.text` as `NULL` and store text in `message.attributedBody` (`NSAttributedString` typedstream BLOB). Decode `attributedBody` whenever `text` is null or empty.
- **Filter non-replies & handle reactions:** Exclude system/group events (`item_type != 0`), **incoming** tapbacks/reactions (`is_from_me = 0 AND associated_message_type != 0`), and tapback removals (`associated_message_type BETWEEN 3000 AND 3007`) as triggers awaiting a reply. **Count your outgoing reactions as responses:** an outgoing added tapback (`is_from_me = 1 AND associated_message_type BETWEEN 2000 AND 2007`) after the other person's latest message counts as having replied (unless a newer incoming message follows it). Skip `is_spam = 1`, `chat.is_blackholed = 1`, `chat.is_archived = 1`, and `chat.is_filtered = 1` unless explicitly requested.
- **Unread / unreplied condition:** Surface chats where either an incoming real message is unread (`is_from_me = 0 AND is_read = 0 AND associated_message_type = 0`) or the latest qualifying event in the chat (normal messages plus your outgoing tapbacks `2000–2007`) has `is_from_me = 0`. Include both 1:1 chats and group chats (`chat.display_name` or participant list).
- **Contact lookup:** Resolve phone numbers and emails (`handle.id`) against macOS Contacts (`~/Library/Application Support/AddressBook/**/AddressBook-v22.abcddb` tables `ZABCDRECORD`, `ZABCDPHONENUMBER`, `ZABCDEMAILADDRESS`) when available.

### 2. WhatsApp (`~/Library/Group Containers/group.net.whatsapp.WhatsApp.shared/ChatStorage.sqlite`)

- **Open & sync WhatsApp first:** WhatsApp Desktop only updates `ChatStorage.sqlite` while the app is running. Before querying WhatsApp, check if it is running (`pgrep -f "WhatsApp.app/Contents/MacOS/WhatsApp"`); if not, launch it (`open -g -a WhatsApp`, or `open -a WhatsApp`) and wait ~5–10 seconds for `ChatStorage.sqlite` / `ChatStorage.sqlite-wal` to sync new messages before reading. If WhatsApp is not installed or not logged in, report that gap clearly.
- **Core tables:** `ZWACHATSESSION` and `ZWAMESSAGE` (`ZWAMESSAGE.ZCHATSESSION = ZWACHATSESSION.Z_PK`).
- **Timestamps:** `ZMESSAGEDATE` uses Apple CoreData seconds; convert to Unix epoch via `ZMESSAGEDATE + 978307200`.
- **Scope & filtering:** Include 1:1 DMs (`ZSESSIONTYPE = 0`) and group chats (`ZSESSIONTYPE = 1`). Exclude hidden, removed, or archived chats (`ZHIDDEN = 1`, `ZREMOVED = 1`, or `ZARCHIVED = 1`) and system group events (`ZGROUPEVENTTYPE != 0`).
- **Unread / unreplied condition:** Surface sessions where `ZUNREADCOUNT > 0` or the latest non-system message has `ZISFROMME = 0`. Ignore incoming reactions as triggers awaiting a reply, and count your outgoing reactions as having responded. Use `ZPARTNERNAME` / `ZCONTACTJID` for thread identity and `ZPUSHNAME` / `ZFROMJID` for group senders.

## Workflow

### 1. Scan & Triage Threads

Identify active unread or unreplied threads across iMessage and WhatsApp that genuinely need a human reply or decision, ordered by most recent activity (flagging explicitly unread threads first). Note when a group chat message is general chatter versus directed at or relevant to the user.

**Suppress non-actionable noise completely:** Silently skip spam, phishing, advertising/promotional texts, automated alerts/2FA/OTPs/shortcodes, and naturally closed threads (e.g., last message is `"ok"`, `"thanks"`, `"sounds good"` with nothing open). Do **not** print, list, or summarize ignored spam, alerts, promos, or closed threads in the response unless the user explicitly asks for them.

### 2. Read At Least 10 Messages of Context

For every person or group chat surfaced, pull **at least the last 10 messages** (more if the active topic started earlier) in chronological order. Do not evaluate a single isolated message without its preceding context.

### 3. Learn the User's Texting Voice

Before drafting any reply, inspect the user's own sent messages (`is_from_me = 1` in iMessage, `ZISFROMME = 1` in WhatsApp):
- Prioritize sent messages **within that specific conversation** to match the relationship's tone (casual, terse, warm, formal, bilingual, etc.).
- Also sample **20–50 recent sent messages** across threads if the thread has few sent messages, noting typical message length, capitalization, punctuation, abbreviations/slang, emoji habits, and how the user opens or closes replies.
- Match that voice strictly so drafts never sound robotic, overly polite, or out of character.

### 4. Output Decision Points & Recommendations

For each surfaced conversation, present:

1. **Thread:** Name (or contact handle), platform (`iMessage` or `WhatsApp`), status (`Unread` / `Unreplied`), and timestamp of the last message.
2. **Context (last 10+ messages):** Brief 1–3 sentence summary of what the conversation is about and what is pending.
3. **Decision Points:** The specific choices the user needs to make (e.g., accept/decline/reschedule, commit to a detail, answer a question, or leave a group thread unacknowledged).
4. **Recommendation:** Direct recommendation on whether to reply, what call to make, and why.
5. **Draft Reply:** A concise, ready-to-send reply (or 1–2 short variants tied to the decision points) written in the user's own texting voice.
