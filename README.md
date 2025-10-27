# 🎬 Twitube - YouTube & Twitch Chat Merger

**Unify your multi-platform streaming experience**

Twitube is a Chrome extension that merges YouTube and Twitch chat messages into a single, unified interface within your Twitch dashboard. Monitor, moderate, and engage with your entire audience across both platforms simultaneously.

---

## 🌟 Why Twitube?

Multi-platform streaming is the future, but managing multiple chat windows is chaotic. Twitube solves this by:

- **📺 Unified Chat View** - See YouTube and Twitch messages side-by-side in your Twitch dashboard
- **⚡ Real-Time Synchronization** - Messages appear instantly with minimal latency
- **🛡️ Cross-Platform Moderation** - Delete messages, timeout, or ban users on both platforms from one interface
- **🎨 Seamless Integration** - Blends naturally into Twitch's native UI with optional masking
- **🔒 Privacy-First** - All processing happens locally in your browser, no data leaves your device

---

## 🚀 Key Features

### For Streamers
- **Never Miss a Message** - Monitor both chats without switching tabs
- **Faster Moderation** - Respond to issues across platforms instantly
- **Better Engagement** - Acknowledge all viewers regardless of platform
- **Professional Workflow** - Built for streamers who stream 9-12 hours regularly

### Technical Highlights
- **YouTube @Handle Support** - Enter `@ChannelName` to instantly connect to live streams
- **Smart Quota Management** - Tracks API usage and optimizes requests
- **Preset Management** - Save favorite channel combinations for quick access
- **OAuth 2.0 Security** - Secure authentication with refresh token support
- **Masking Mode** - Blend YouTube messages into Twitch's native styling

---

## 📊 How It Works

```
┌─────────────┐         ┌──────────────┐         ┌─────────────┐
│  YouTube    │────────▶│   Twitube    │◀────────│   Twitch    │
│  Live Chat  │  API v3 │   Extension  │   IRC   │  Live Chat  │
└─────────────┘         └──────┬───────┘         └─────────────┘
                               │
                               ▼
                    ┌──────────────────┐
                    │ Twitch Dashboard │
                    │  Unified Chat    │
                    └──────────────────┘
```

1. **Authenticate** - Sign in with both YouTube and Twitch accounts
2. **Connect** - Enter YouTube stream URL/handle and Twitch channel
3. **Monitor** - See merged chat in your Twitch dashboard
4. **Moderate** - Click usernames for moderation options (delete, timeout, ban)

---

## 🔧 Technical Architecture

### Chrome Extension (Manifest V3)
- **Service Worker** - Handles API calls, OAuth, WebSocket connections
- **Content Scripts** - Injects YouTube messages into Twitch DOM
- **Popup UI** - Configuration and status monitoring interface

### YouTube Data API v3 Integration
| Method | Cost | Usage |
|--------|------|-------|
| `liveChatMessages.list` | 5 units | Every 5s during stream |
| `videos.list` | 1 unit | Stream initialization |
| `search.list` | 100 units | @handle discovery |
| `liveChatMessages.delete` | 50 units | Moderation action |
| `liveChatBans.insert` | 50 units | Ban/timeout action |

### Quota Optimization
- Respects `pollingIntervalMillis` from API responses
- Client-side quota tracking with pre-flight checks
- Message caching (max 500, 30-min TTL)
- Automatic polling halt when quota approaches limit
- User notifications at 80% and 95% thresholds

---

## 📈 Usage Statistics

### Quota Requirements
- **Average streaming session**: 10 hours
- **Polling frequency**: 5 seconds (per YouTube guidelines)
- **Requests per hour**: 720 requests
- **Units per hour**: 3,600 units
- **Units per 10-hour session**: ~43,200 units

### Scale Projections
| Users | Daily Active | Daily Quota Needed |
|-------|-------------|-------------------|
| 50    | 15 (30%)    | 540,000 units     |
| 200   | 60 (30%)    | 2,160,000 units   |
| 500   | 150 (30%)   | 5,400,000 units   |

---

## 🛡️ Privacy & Compliance

### Data Privacy
- ✅ OAuth tokens stored locally (`chrome.storage.local`)
- ✅ Zero external servers - all processing client-side
- ✅ Messages cached in browser only (session duration)
- ✅ No telemetry, analytics, or tracking
- ✅ No data collection or sharing

### YouTube API Terms Compliance
- ✅ Official API only (no scraping)
- ✅ User authentication required
- ✅ Messages shown only to authenticated owner/moderator
- ✅ No public redistribution of YouTube content
- ✅ Respects rate limits and quota policies
- ✅ 30-day data retention maximum

### Twitch Terms Compliance
- ✅ Personal monitoring only (not for public stream overlay)
- ✅ No automated actions or spam
- ✅ Respects Twitch community guidelines
- ⚠️ **Note**: For on-stream displays, use OBS browser sources instead

---

## 🎯 Target Audience

### Primary Users
- **Multi-platform streamers** broadcasting on YouTube + Twitch
- **Professional content creators** streaming 9-12 hours regularly
- **Gaming streamers** managing high-volume chats
- **Educators & coaches** engaging with students across platforms

### Use Cases
- Monitor both chats during 12-hour charity streams
- Moderate toxic behavior across platforms instantly
- Respond to technical questions from either audience
- Track donations and super chats from both platforms
- Build unified community engagement

---

## 🚧 Roadmap

### Phase 1: Beta Testing (Months 1-2)
- 10-20 closed beta testers
- Gather feedback on UX and performance
- Optimize quota usage patterns

### Phase 2: Limited Release (Months 3-4)
- 50 active users
- Chrome Web Store soft launch
- Monitor API usage and stability

### Phase 3: Public Release (Months 5-6)
- Full Chrome Web Store publication
- 500+ users target
- Community-driven feature requests

### Future Features (Under Consideration)
- 📊 Cross-platform analytics dashboard
- 🎨 Custom message styling and themes
- 🔔 Keyword alerts and notifications
- 📝 Chat replay and export
- 🤖 Basic auto-moderation filters
- 💬 Discord integration

---

## 📦 Installation

### From Chrome Web Store (Coming Soon)
1. Visit Chrome Web Store (pending publication)
2. Click "Add to Chrome"
3. Follow setup wizard

### Manual Installation (Development)
Available to beta testers upon request.

---

## 🔐 Security

- **OAuth 2.0** with authorization code flow
- **Refresh tokens** for persistent authentication
- **No client secrets** exposed (Desktop app credentials)
- **Local storage only** - chrome.storage.local encrypted by browser
- **No external requests** except to YouTube/Twitch APIs
- **Code review** available on request for security audit

---

## 📄 License & Attribution

**License**: Private/Commercial (Proprietary)
**Developer**: [@Amoner](https://github.com/Amoner)
**Version**: 1.0.2
**Last Updated**: January 2025

---

## 📞 Support & Documentation

- 📖 [Technical Overview](docs/TECHNICAL_OVERVIEW.md)
- 🔒 [Privacy Policy](docs/PRIVACY_POLICY.md)
- 📋 [Quota Request Details](docs/QUOTA_REQUEST.md)
- 🏗️ [Architecture Diagram](docs/ARCHITECTURE.md)

---

## 🙏 YouTube API Quota Request

This extension requires increased YouTube API quota to support the streaming community.

**Current Status**:
- ✅ Fully functional with default quota (2.5 hours/day per user)
- ⏳ Pending quota increase for production scale
- 🎯 Target: 500,000 units/day for 50 initial users

**Why This Matters**:
Multi-platform streaming is essential for content creators to maximize reach and revenue. Twitube democratizes professional-grade chat management tools that were previously only available through expensive third-party services.

See [QUOTA_REQUEST.md](docs/QUOTA_REQUEST.md) for detailed justification.

---

<div align="center">

**Built for streamers, by streamers** 🎮

Made with ❤️ for the streaming community

[📖 Documentation](docs/) | [🔒 Privacy Policy](docs/PRIVACY_POLICY.md)

</div>

---

<sub>YouTube and the YouTube logo are trademarks of Google LLC. Twitch and the Twitch logo are trademarks of Twitch Interactive, Inc. This project is not affiliated with, endorsed by, or sponsored by Google or Twitch.</sub>
