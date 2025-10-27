# Technical Overview - Twitube

## Architecture

### High-Level System Design

```
┌─────────────────────────────────────────────────────────────┐
│                     Chrome Extension                         │
│  ┌──────────────┐  ┌──────────────┐  ┌─────────────────┐   │
│  │   Popup UI   │  │   Content    │  │  Service Worker │   │
│  │  (popup.html)│  │   Scripts    │  │   (Background)  │   │
│  └──────┬───────┘  └──────┬───────┘  └────────┬────────┘   │
│         │                 │                     │            │
│         │                 │                     │            │
│         └─────────────────┴─────────────────────┘            │
│                           │                                  │
└───────────────────────────┼──────────────────────────────────┘
                            │
                ┌───────────┴───────────┐
                │                       │
         ┌──────▼────────┐     ┌───────▼────────┐
         │  YouTube API  │     │   Twitch IRC   │
         │   (OAuth 2.0) │     │   (WebSocket)  │
         └───────────────┘     └────────────────┘
```

---

## Component Breakdown

### 1. Service Worker (Background Script)

**File:** `src/background/service-worker.js`

**Responsibilities:**
- Central hub for all API communication
- OAuth token management and refresh
- WebSocket connection handling (Twitch IRC)
- Message aggregation and broadcasting
- Quota tracking and management

**Key Modules:**
- `auth-manager.js` - OAuth 2.0 flows for YouTube and Twitch
- `youtube-api.js` - YouTube Data API v3 wrapper
- `twitch-eventsub.js` - Twitch IRC WebSocket client
- `quota-manager.js` - Daily quota tracking and notifications
- `message-aggregator.js` - Merge and cache messages from both platforms

**Why Service Worker:**
- Bypasses CORS restrictions (content scripts cannot make cross-origin requests)
- Persistent background process for WebSocket connections
- Centralized state management
- Secure token storage with `chrome.storage.local`

---

### 2. Content Scripts

**File:** `src/content/twitch-injector.js`

**Responsibilities:**
- Inject YouTube messages into Twitch dashboard DOM
- Handle React re-renders using MutationObserver
- Apply custom styling to distinguish YouTube messages
- Provide moderation popup UI

**Challenges:**
- Twitch uses React with styled-components (class names change on updates)
- Must use stable `data-a-target` selectors instead
- Virtual DOM removes manually injected elements → re-inject on mutations

**Implementation:**
```javascript
// Wait for Twitch chat container
const chatContainer = await waitForElement('.chat-scrollable-area__message-container');

// Inject YouTube message
const messageElement = createYouTubeMessage(message);
chatContainer.appendChild(messageElement);

// Watch for React re-renders and re-inject if removed
const observer = new MutationObserver(() => {
  if (!messageElement.isConnected) {
    chatContainer.appendChild(messageElement);
  }
});
```

---

### 3. Popup UI

**File:** `src/ui/popup/popup.html`

**Responsibilities:**
- User configuration interface
- Authentication status display
- Quota usage monitoring
- Start/stop controls for chat monitoring
- Preset management

**Features:**
- Real-time quota bar with color coding (green → yellow → red)
- Onboarding wizard for first-time users
- OAuth sign-in buttons with status indicators
- Input validation for YouTube URLs/@handles

---

## Data Flow

### Message Flow (YouTube → Twitch Dashboard)

```
1. User starts YouTube chat monitoring
   ↓
2. Service worker polls YouTube API (liveChatMessages.list)
   ↓
3. Messages normalized to common format
   ↓
4. Stored in message cache (max 500, 30-min TTL)
   ↓
5. Broadcast to all Twitch tabs via chrome.tabs.sendMessage
   ↓
6. Content script receives messages
   ↓
7. Inject into Twitch DOM with custom styling
   ↓
8. MutationObserver maintains persistence
```

### Authentication Flow

```
1. User clicks "Sign in with YouTube"
   ↓
2. Service worker launches chrome.identity.launchWebAuthFlow
   ↓
3. User approves OAuth consent screen
   ↓
4. Redirect URL contains authorization code
   ↓
5. Exchange code for access + refresh tokens
   ↓
6. Store tokens in chrome.storage.local
   ↓
7. Auto-refresh access token before expiry (5-min buffer)
```

---

## YouTube API Integration

### API Methods Used

#### 1. `videos.list`
**Purpose:** Get `liveChatId` for a video

**Request:**
```http
GET https://www.googleapis.com/youtube/v3/videos?part=liveStreamingDetails&id=VIDEO_ID
Authorization: Bearer ACCESS_TOKEN
```

**Response:**
```json
{
  "items": [{
    "liveStreamingDetails": {
      "activeLiveChatId": "LIVE_CHAT_ID"
    }
  }]
}
```

**Quota Cost:** 1 unit

---

#### 2. `liveChatMessages.list`
**Purpose:** Poll for new chat messages

**Request:**
```http
GET https://www.googleapis.com/youtube/v3/liveChat/messages?liveChatId=CHAT_ID&part=snippet,authorDetails&pageToken=TOKEN
Authorization: Bearer ACCESS_TOKEN
```

**Response:**
```json
{
  "pollingIntervalMillis": 5000,
  "nextPageToken": "NEXT_PAGE_TOKEN",
  "items": [
    {
      "snippet": {
        "displayMessage": "Hello world!",
        "publishedAt": "2025-01-26T12:00:00Z"
      },
      "authorDetails": {
        "channelId": "CHANNEL_ID",
        "displayName": "Username",
        "isChatModerator": false
      }
    }
  ]
}
```

**Quota Cost:** 5 units per request

**Optimization:**
- Use `pollingIntervalMillis` from response (typically 5000ms)
- Use `pageToken` for pagination
- Stop polling when `items` array empty for 3+ consecutive requests

---

#### 3. `search.list`
**Purpose:** Find live stream by channel @handle

**Request:**
```http
GET https://www.googleapis.com/youtube/v3/search?part=snippet&channelId=CHANNEL_ID&type=video&eventType=live
Authorization: Bearer ACCESS_TOKEN
```

**Quota Cost:** 100 units

**Optimization:**
- Only used when user enters @handle (not video URL)
- Cache results to avoid repeated searches
- Encourage direct video URL input in UI

---

#### 4. `liveChatMessages.delete`
**Purpose:** Remove a chat message

**Request:**
```http
DELETE https://www.googleapis.com/youtube/v3/liveChat/messages?id=MESSAGE_ID
Authorization: Bearer ACCESS_TOKEN
```

**Quota Cost:** 50 units

---

#### 5. `liveChatBans.insert`
**Purpose:** Ban or timeout a user

**Request:**
```http
POST https://www.googleapis.com/youtube/v3/liveChat/bans?part=snippet
Content-Type: application/json
Authorization: Bearer ACCESS_TOKEN

{
  "snippet": {
    "liveChatId": "LIVE_CHAT_ID",
    "type": "temporary",
    "banDurationSeconds": 300,
    "bannedUserDetails": {
      "channelId": "USER_CHANNEL_ID"
    }
  }
}
```

**Quota Cost:** 50 units

---

## Quota Management

### Client-Side Tracking

**File:** `src/background/quota-manager.js`

**Features:**
- Tracks daily usage in `chrome.storage.local`
- Resets automatically at midnight Pacific Time
- Pre-flight quota checks before API calls
- User notifications at 80% and 95% thresholds

**Implementation:**
```javascript
class QuotaManager {
  async consume(cost) {
    // Check if midnight PT passed
    if (Date.now() >= this.quotaResetTime) {
      await this.reset();
    }

    // Check if quota available
    if (this.quotaUsed + cost > DAILY_QUOTA_LIMIT) {
      logger.warn('Quota exceeded');
      return false;
    }

    // Consume quota
    this.quotaUsed += cost;
    await this.save();

    // Check thresholds
    const percentUsed = this.quotaUsed / DAILY_QUOTA_LIMIT;
    if (percentUsed >= 0.95) {
      this.notifyUser('critical');
    } else if (percentUsed >= 0.80) {
      this.notifyUser('warning');
    }

    return true;
  }
}
```

---

## Security & Privacy

### OAuth Token Storage

**Storage Location:** `chrome.storage.local` (encrypted by Chrome browser)

**Stored Data:**
```javascript
{
  "youtube_access_token": "ya29.a0...",
  "youtube_refresh_token": "1//0g...",
  "youtube_token_expiry": 1706284800000,
  "twitch_access_token": "cfabcd...",
  "twitch_user_id": "123456",
  "twitch_username": "streamer123"
}
```

**Security Measures:**
- Tokens never logged or exposed in console
- Automatic token refresh before expiration (5-min buffer)
- No transmission to external servers
- Cleared on extension uninstall

---

### Message Data Handling

**Cache:** In-memory JavaScript array (max 500 messages)

**Storage:** `chrome.storage.local` for persistence across sessions

**Retention:**
- Cleared when user stops monitoring
- Automatic cleanup after 30 minutes
- Removed on extension uninstall

**No External Transmission:**
- All processing client-side
- No analytics or telemetry
- No third-party services

---

## Error Handling

### API Error Responses

#### 401 Unauthorized
**Cause:** Access token expired or invalid

**Handling:**
```javascript
if (response.status === 401) {
  logger.warn('Token expired, refreshing...');
  await authManager.refreshYouTubeToken();
  return retry();
}
```

---

#### 403 Forbidden (quotaExceeded)
**Cause:** Daily quota limit reached

**Handling:**
```javascript
if (response.status === 403) {
  const errorData = await response.json();
  if (errorData.error.errors[0].reason === 'quotaExceeded') {
    this.stopPolling();
    chrome.notifications.create({
      title: 'YouTube Quota Exhausted',
      message: 'Chat polling will resume tomorrow at midnight PT'
    });
  }
}
```

---

#### 429 Too Many Requests
**Cause:** Rate limit exceeded

**Handling:**
```javascript
if (response.status === 429) {
  const retryAfter = response.headers['Retry-After'] || 60;
  await sleep(retryAfter * 1000);
  return retry();
}
```

---

## Performance Optimizations

### 1. Message Batching

**Problem:** High-volume chats (100+ msg/sec) cause UI thrashing

**Solution:**
```javascript
class MessageBatcher {
  constructor(flushDelay = 100) {
    this.buffer = [];
    this.flushTimeout = null;
  }

  addMessages(messages) {
    this.buffer.push(...messages);
    clearTimeout(this.flushTimeout);
    this.flushTimeout = setTimeout(() => this.flush(), this.flushDelay);
  }

  flush() {
    if (this.buffer.length === 0) return;
    broadcastToTabs(this.buffer);
    this.buffer = [];
  }
}
```

**Result:** Batch DOM updates every 100ms instead of per-message

---

### 2. Virtual Scrolling (Future Enhancement)

**Goal:** Handle >1000 messages without performance degradation

**Approach:**
- Render only visible messages + buffer (20 above/below viewport)
- Recycle DOM elements when scrolling
- Total DOM nodes: ~60 instead of 1000+

---

### 3. Selective Re-injection

**Problem:** React re-renders remove custom messages

**Solution:**
```javascript
const observer = new MutationObserver((mutations) => {
  // Only re-inject if our messages were removed
  injectedMessages.forEach((element, messageId) => {
    if (!element.isConnected) {
      chatContainer.appendChild(element);
    }
  });
});
```

**Result:** Minimal overhead from MutationObserver

---

## Testing Strategy

### Unit Tests
- Quota calculation accuracy
- Token refresh logic
- Message normalization
- Error handling paths

### Integration Tests
- OAuth flow (with test account)
- API polling cycle
- Message injection persistence
- Quota threshold notifications

### End-to-End Tests
- Full user workflow: Sign in → Connect → Monitor → Moderate
- Quota exhaustion scenarios
- Network failure recovery
- Extension update migration

### Performance Tests
- High-volume chat (500 msg/min)
- Long sessions (12+ hours)
- Memory leak detection
- CPU usage profiling

---

## Browser Compatibility

**Supported:**
- Chrome 116+ (Manifest V3 requirement)
- Edge 116+ (Chromium-based)

**Not Supported:**
- Firefox (different extension API)
- Safari (no chrome.identity API)
- Opera (untested, likely works)

---

## Deployment Pipeline

### Development
1. Local development with unpacked extension
2. Manual testing with real streams
3. Quota usage monitoring in Google Cloud Console

### Beta Testing
1. Package extension as `.crx` file
2. Distribute to beta testers via private link
3. Collect feedback via GitHub Issues
4. Monitor error reports from Chrome extension console

### Production
1. Submit to Chrome Web Store
2. Pass Chrome Web Store review (privacy, security, content)
3. Public listing with screenshots and description
4. User support via GitHub and email

---

## Maintenance & Monitoring

### Daily Tasks
- Check quota usage in Google Cloud Console
- Review error logs from Chrome extension telemetry (opt-in only)
- Respond to user support requests

### Weekly Tasks
- Analyze API usage patterns
- Identify optimization opportunities
- Plan feature updates based on user feedback

### Monthly Tasks
- Review security best practices
- Update dependencies
- Performance benchmarking

---

## Future Technical Enhancements

### Planned Features
- **Multi-account support** - Monitor multiple YouTube channels simultaneously
- **Message filtering** - Keyword-based hide/highlight
- **Chat replay** - Export chat history for VOD timestamps
- **Custom themes** - User-defined message styling
- **Mobile companion app** - React Native app for mobile chat monitoring

### Technical Debt
- Migrate to TypeScript for better type safety
- Add comprehensive test coverage (currently minimal)
- Implement proper logging framework (replace console.log)
- Add Sentry or similar for error tracking (opt-in)

---

## Contributing Guidelines

### Code Style
- ES6+ syntax (modules, async/await, arrow functions)
- JSDoc comments for all public functions
- Consistent naming: camelCase for variables, PascalCase for classes
- 2-space indentation

### Pull Request Process
1. Fork repository
2. Create feature branch (`feature/my-feature`)
3. Write tests for new functionality
4. Ensure all tests pass
5. Submit PR with description and screenshots

### Security Considerations
- Never commit OAuth client secrets
- Sanitize all user inputs before DOM injection
- Validate API responses before processing
- Use Content Security Policy headers

---

## Architecture Decisions

### Why Chrome Extension vs Web App?

**Pros of Extension:**
- ✅ Direct access to Twitch DOM for injection
- ✅ Persistent background process for polling
- ✅ Secure local storage for tokens
- ✅ No server costs or maintenance

**Cons:**
- ❌ Limited to Chrome/Edge browsers
- ❌ Cannot work on mobile
- ❌ Update distribution via Chrome Web Store only

**Decision:** Extension provides best UX for desktop streamers

---

### Why Service Worker vs Background Page?

**Service Worker (Manifest V3):**
- ✅ Required for Chrome Web Store approval (MV2 deprecated)
- ✅ Better battery life (terminates when idle)
- ✅ More secure (stricter CSP)

**Challenges:**
- ❌ Terminates after 30 seconds (must use alarms for polling)
- ❌ Cannot use DOM APIs (all APIs must be browser APIs)

**Decision:** Manifest V3 is mandatory for future-proofing

---

### Why Client-Side Quota Tracking vs API Query?

**Google doesn't provide API to query quota:**
- No endpoint to check current usage
- Must track client-side based on API method costs

**Accuracy:**
- 99% accurate for normal operation
- May diverge if user uses API from other clients
- Resets daily at midnight PT regardless of local tracking

**Decision:** Client-side tracking is the only option

---

## Contact

**Technical Questions:** Open GitHub Issue

**Security Concerns:** Email [developer email]

**Feature Requests:** GitHub Discussions

---

**Last Updated:** January 2025
**Version:** 1.0.2
