# Architecture Diagram - Twitube

## System Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          Chrome Browser                                  │
│                                                                          │
│  ┌────────────────────────────────────────────────────────────────┐    │
│  │                    Twitube Extension                            │    │
│  │                                                                 │    │
│  │  ┌─────────────┐      ┌──────────────┐      ┌──────────────┐  │    │
│  │  │  Popup UI   │      │   Content    │      │   Service    │  │    │
│  │  │             │      │   Scripts    │      │   Worker     │  │    │
│  │  │ - Config    │      │              │      │              │  │    │
│  │  │ - Auth      │◀────▶│ - DOM Inject │◀────▶│ - API Calls  │  │    │
│  │  │ - Status    │      │ - Styling    │      │ - OAuth      │  │    │
│  │  │ - Presets   │      │ - Moderation │      │ - WebSocket  │  │    │
│  │  └─────────────┘      └──────────────┘      └───────┬──────┘  │    │
│  │                                                      │         │    │
│  └──────────────────────────────────────────────────────┼─────────┘    │
│                                                         │              │
└─────────────────────────────────────────────────────────┼──────────────┘
                                                          │
                            ┌─────────────────────────────┴──────────┐
                            │                                        │
                ┌───────────▼──────────┐               ┌────────────▼─────────┐
                │   YouTube Data API   │               │   Twitch IRC API     │
                │                      │               │                      │
                │ - OAuth 2.0          │               │ - WebSocket          │
                │ - REST API           │               │ - Real-time chat     │
                │ - Quota: 10k/day     │               │ - No quota limit     │
                └──────────────────────┘               └──────────────────────┘
```

---

## Component Interactions

### 1. User Authentication Flow

```
┌──────┐                    ┌────────────┐                  ┌──────────┐
│ User │                    │  Service   │                  │ YouTube  │
│      │                    │  Worker    │                  │   API    │
└──┬───┘                    └─────┬──────┘                  └────┬─────┘
   │                              │                              │
   │ Click "Sign in with YouTube" │                              │
   ├─────────────────────────────▶│                              │
   │                              │                              │
   │                              │ chrome.identity.launchWebAuthFlow
   │                              ├─────────────────────────────▶│
   │                              │                              │
   │                              │     OAuth Consent Screen     │
   │◀─────────────────────────────┼──────────────────────────────┤
   │                              │                              │
   │ Approve Permissions          │                              │
   ├─────────────────────────────▶│                              │
   │                              │                              │
   │                              │   Authorization Code         │
   │                              │◀─────────────────────────────┤
   │                              │                              │
   │                              │ Exchange code for tokens     │
   │                              ├─────────────────────────────▶│
   │                              │                              │
   │                              │ Access Token + Refresh Token │
   │                              │◀─────────────────────────────┤
   │                              │                              │
   │                              │ Store in chrome.storage.local│
   │                              ├──────────────┐               │
   │                              │              │               │
   │                              │◀─────────────┘               │
   │                              │                              │
   │     "Authenticated!"         │                              │
   │◀─────────────────────────────┤                              │
   │                              │                              │
```

---

### 2. Chat Polling Flow

```
┌────────────┐            ┌──────────────┐            ┌─────────────┐
│  Service   │            │   YouTube    │            │   Content   │
│  Worker    │            │     API      │            │   Script    │
└─────┬──────┘            └──────┬───────┘            └──────┬──────┘
      │                          │                           │
      │ Start Polling            │                           │
      ├─────────────────────────▶│                           │
      │                          │                           │
      │ GET /liveChatMessages    │                           │
      ├─────────────────────────▶│                           │
      │                          │                           │
      │ Response (5 units)       │                           │
      │◀─────────────────────────┤                           │
      │ {                        │                           │
      │   items: [...messages],  │                           │
      │   pollingIntervalMillis: 5000                        │
      │ }                        │                           │
      │                          │                           │
      │ Normalize Messages       │                           │
      ├────────────┐             │                           │
      │            │             │                           │
      │◀───────────┘             │                           │
      │                          │                           │
      │ Broadcast to Tabs        │                           │
      ├──────────────────────────────────────────────────────▶│
      │ chrome.tabs.sendMessage  │                           │
      │                          │                           │
      │                          │        Inject into DOM    │
      │                          │                      ┌────┤
      │                          │                      │    │
      │                          │                      └───▶│
      │                          │                           │
      │ Wait 5s (pollingIntervalMillis)                      │
      ├────────────┐             │                           │
      │            │             │                           │
      │◀───────────┘             │                           │
      │                          │                           │
      │ Repeat Polling...        │                           │
      ├─────────────────────────▶│                           │
      │                          │                           │
```

---

### 3. Moderation Action Flow

```
┌──────┐         ┌──────────┐         ┌────────────┐         ┌──────────┐
│ User │         │ Content  │         │  Service   │         │ YouTube  │
│      │         │  Script  │         │  Worker    │         │   API    │
└──┬───┘         └────┬─────┘         └─────┬──────┘         └────┬─────┘
   │                  │                     │                     │
   │ Click Username   │                     │                     │
   ├─────────────────▶│                     │                     │
   │                  │                     │                     │
   │                  │ Show Popup          │                     │
   │                  ├──────────┐          │                     │
   │                  │          │          │                     │
   │                  │◀─────────┘          │                     │
   │                  │                     │                     │
   │ Click "Ban User" │                     │                     │
   ├─────────────────▶│                     │                     │
   │                  │                     │                     │
   │                  │ chrome.runtime.sendMessage               │
   │                  ├────────────────────▶│                     │
   │                  │ { type: 'banYouTubeUser',                │
   │                  │   userId: '...',    │                     │
   │                  │   duration: null }  │                     │
   │                  │                     │                     │
   │                  │                     │ POST /liveChatBans  │
   │                  │                     ├────────────────────▶│
   │                  │                     │ (50 units)          │
   │                  │                     │                     │
   │                  │                     │ Success Response    │
   │                  │                     │◀────────────────────┤
   │                  │                     │                     │
   │                  │ { success: true }   │                     │
   │                  │◀────────────────────┤                     │
   │                  │                     │                     │
   │  "User Banned!"  │                     │                     │
   │◀─────────────────┤                     │                     │
   │                  │                     │                     │
```

---

## Data Storage Architecture

```
┌─────────────────────────────────────────────────────────┐
│               chrome.storage.local                      │
│  (Encrypted by Chrome, Persistent)                      │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ OAuth Tokens                                    │    │
│  │ ─────────────────────────────────────────────   │    │
│  │ - youtube_access_token                          │    │
│  │ - youtube_refresh_token                         │    │
│  │ - youtube_token_expiry                          │    │
│  │ - twitch_access_token                           │    │
│  │ - twitch_user_id                                │    │
│  │ - twitch_username                               │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Settings & Preferences                          │    │
│  │ ─────────────────────────────────────────────   │    │
│  │ - saved_presets: [...]                          │    │
│  │ - settings_mask_youtube: true/false             │    │
│  │ - active_youtube_chat_id                        │    │
│  │ - active_twitch_channel                         │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Quota Tracking                                  │    │
│  │ ─────────────────────────────────────────────   │    │
│  │ - youtube_quota_used: 1234                      │    │
│  │ - youtube_quota_reset: 1706284800000            │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Message Cache (Temporary)                       │    │
│  │ ─────────────────────────────────────────────   │    │
│  │ - recent_messages: [                            │    │
│  │     {                                           │    │
│  │       id: "msg123",                             │    │
│  │       platform: "youtube",                      │    │
│  │       author: "Username",                       │    │
│  │       text: "Hello!",                           │    │
│  │       timestamp: 1706284800000                  │    │
│  │     },                                          │    │
│  │     ...                                         │    │
│  │   ]  (max 500 messages)                         │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│         In-Memory JavaScript (Volatile)                 │
│  (Cleared on extension reload)                          │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Active State                                    │    │
│  │ ─────────────────────────────────────────────   │    │
│  │ - isPolling: true/false                         │    │
│  │ - liveChatId: "..."                             │    │
│  │ - pageToken: "..."                              │    │
│  │ - pollingIntervalMs: 5000                       │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
│  ┌────────────────────────────────────────────────┐    │
│  │ Message Batcher Buffer                          │    │
│  │ ─────────────────────────────────────────────   │    │
│  │ - buffer: [msg1, msg2, ...]                     │    │
│  │ - flushTimeout: timeoutId                       │    │
│  └────────────────────────────────────────────────┘    │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

---

## Quota Management Flow

```
┌────────────┐
│   Start    │
└─────┬──────┘
      │
      ▼
┌──────────────────────────┐
│ Check if midnight PT     │
│ passed since last reset  │
└─────┬────────────────────┘
      │
      ├─ YES ──▶ Reset quota to 0
      │          Set next reset time
      │          Save to storage
      │
      ▼
┌──────────────────────────┐
│ Check if quota available │
│ for this operation       │
└─────┬────────────────────┘
      │
      ├─ NO ──▶ Return false
      │         Log "Quota exceeded"
      │         Notify user
      │         Stop polling
      │
      ▼
┌──────────────────────────┐
│ Consume quota units      │
│ (add cost to counter)    │
└─────┬────────────────────┘
      │
      ▼
┌──────────────────────────┐
│ Save updated quota       │
│ to chrome.storage.local  │
└─────┬────────────────────┘
      │
      ▼
┌──────────────────────────┐
│ Check threshold warnings │
└─────┬────────────────────┘
      │
      ├─ ≥95% ──▶ Show critical notification
      ├─ ≥80% ──▶ Show warning notification
      │
      ▼
┌──────────────────────────┐
│ Return true (success)    │
└──────────────────────────┘
```

---

## Message Injection into Twitch DOM

```
1. Wait for Twitch chat container to load
   └─▶ MutationObserver on <body>
       └─▶ Check for .chat-scrollable-area__message-container

2. Receive messages from service worker
   └─▶ chrome.runtime.onMessage listener

3. Create message element
   ┌────────────────────────────────────────┐
   │ <div data-custom-source="youtube">     │
   │   <div class="username">@Username</div>│
   │   <div class="message">Hello!</div>    │
   │   <div class="timestamp">12:34 PM</div>│
   │ </div>                                  │
   └────────────────────────────────────────┘

4. Apply styling
   ├─ If masking enabled:
   │  └─▶ Use Twitch-like styling (blend in)
   └─ If masking disabled:
      └─▶ Red background, YouTube badge

5. Inject into DOM
   └─▶ chatContainer.appendChild(messageElement)

6. Watch for React re-renders
   └─▶ MutationObserver on chatContainer
       └─▶ If messageElement.isConnected == false
           └─▶ Re-inject messageElement
```

---

## Error Handling Flow

```
API Call
   │
   ▼
┌─────────────┐
│ Fetch API   │
└──────┬──────┘
       │
       ├─ Success (200) ──▶ Process Response ──▶ Return Data
       │
       ├─ 401 Unauthorized ──▶ Refresh Token ──▶ Retry
       │                       │
       │                       └─ Refresh Failed ──▶ Require Re-auth
       │
       ├─ 403 Forbidden ──▶ Parse Error Body
       │                    │
       │                    ├─ quotaExceeded ──▶ Stop Polling
       │                    │                    Show Notification
       │                    │                    "Quota exhausted"
       │                    │
       │                    └─ forbidden ──▶ Show Error
       │                                    "Access forbidden"
       │
       ├─ 429 Too Many Requests ──▶ Exponential Backoff
       │                            │
       │                            └─▶ Retry after delay
       │
       └─ 5xx Server Error ──▶ Retry with backoff (max 3 attempts)
                               │
                               └─ All retries failed ──▶ Show Error
                                                         Stop Polling
```

---

## Deployment Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Development                              │
│                                                              │
│  ┌────────────┐        ┌─────────────┐       ┌───────────┐ │
│  │   Code     │  git   │   GitHub    │ clone │  Local    │ │
│  │  (Local)   │───────▶│ Repository  │──────▶│  Testing  │ │
│  └────────────┘  push  └─────────────┘       └───────────┘ │
│                                                              │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           │ Package
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                  Chrome Web Store                           │
│                                                              │
│  ┌────────────┐        ┌─────────────┐      ┌────────────┐ │
│  │  Submit    │ review │  Approval   │ pub  │   Public   │ │
│  │  Package   │───────▶│   Process   │─────▶│  Listing   │ │
│  └────────────┘        └─────────────┘      └────────────┘ │
│                                                              │
└──────────────────────────┬───────────────────────────────────┘
                           │
                           │ Auto-update
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                      End Users                              │
│                                                              │
│  ┌────────────┐        ┌─────────────┐      ┌────────────┐ │
│  │  Chrome    │ fetch  │  Extension  │ run  │   Active   │ │
│  │  Browser   │───────▶│   Package   │─────▶│ Extension  │ │
│  └────────────┘        └─────────────┘      └────────────┘ │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Network Communication

```
Extension (Service Worker)
        │
        ├─────────────────────────────────────────┐
        │                                         │
        ▼                                         ▼
┌──────────────────┐                    ┌─────────────────┐
│  YouTube API     │                    │   Twitch IRC    │
│  (HTTPS REST)    │                    │   (WebSocket)   │
├──────────────────┤                    ├─────────────────┤
│ googleapis.com   │                    │ irc-ws.chat.    │
│                  │                    │ twitch.tv       │
│ Endpoints:       │                    │                 │
│ - /videos        │                    │ Protocol:       │
│ - /liveChatMsg   │                    │ - Connect       │
│ - /search        │                    │ - PASS oauth:...│
│ - /channels      │                    │ - NICK username │
│ - /liveChatBans  │                    │ - JOIN #channel │
│                  │                    │ - PRIVMSG       │
│ Auth:            │                    │                 │
│ Bearer <token>   │                    │ Auth:           │
│                  │                    │ OAuth token     │
└──────────────────┘                    └─────────────────┘

NO OTHER EXTERNAL CONNECTIONS
```

---

**Last Updated:** January 2025
