# Privacy Policy - Twitube

**Last Updated:** January 2025
**Effective Date:** January 2025
**Version:** 1.0

---

## Introduction

Twitube ("we", "our", "the extension") is a Chrome browser extension that helps live streamers monitor and moderate YouTube and Twitch chat messages in a unified interface. This Privacy Policy explains how we collect, use, store, and protect your information.

**Developer:** @Amoner
**Contact:** [GitHub Issues](https://github.com/Amoner/twitube-docs/issues)

---

## Our Privacy Commitment

🔒 **We do NOT collect, store, or transmit your personal data to any external servers.**

All data processing happens **locally in your browser**. Your chat messages, authentication tokens, and usage data never leave your device.

---

## Information We Collect

### 1. Authentication Tokens (Required)

**What:**
- YouTube OAuth 2.0 access token and refresh token
- Twitch OAuth 2.0 access token
- Token expiration timestamps
- Twitch user ID and username

**Why:**
- Authenticate API requests to YouTube and Twitch
- Retrieve live chat messages
- Perform moderation actions (delete, ban, timeout)

**Where Stored:**
- `chrome.storage.local` (encrypted by Chrome browser)
- Never transmitted to external servers
- Automatically cleared when you uninstall the extension

**How to Delete:**
1. Click "Sign Out" button in Twitube popup
2. Or uninstall the extension
3. Or revoke access at https://myaccount.google.com/permissions

---

### 2. Chat Messages (Temporary)

**What:**
- YouTube and Twitch chat messages from streams you monitor
- Message text, author name, timestamp, platform
- User IDs and channel IDs

**Why:**
- Display messages in unified chat interface
- Enable moderation actions
- Cache recent messages for performance

**Where Stored:**
- In-memory JavaScript array (max 500 messages)
- `chrome.storage.local` for session persistence
- Automatically cleared after 30 minutes or when monitoring stops

**Retention:**
- **Maximum:** 30 minutes during active monitoring
- **Deleted when:**
  - You stop monitoring a stream
  - Extension is closed/reloaded
  - 30 minutes pass since last message
  - Extension is uninstalled

**Third-Party Access:** None. Messages never sent to external servers.

---

### 3. Extension Settings

**What:**
- Saved presets (YouTube/Twitch channel combinations)
- UI preferences (masking mode enabled/disabled)
- Quota usage tracking (units consumed per day)

**Why:**
- Remember your preferred channels
- Track API quota to prevent overuse
- Personalize user experience

**Where Stored:**
- `chrome.storage.local`
- Never transmitted externally

---

### 4. Diagnostic Logs (Local Only)

**What:**
- Error messages and stack traces
- API request/response logs
- Quota consumption events

**Why:**
- Debugging issues
- Monitoring extension health
- Optimizing performance

**Where Stored:**
- Browser console only (visible via Chrome DevTools)
- Not collected or transmitted
- Cleared when browser/tab closed

**User Control:**
- You can view logs anytime by opening DevTools (F12)
- Logs are never sent to us automatically

---

## Information We Do NOT Collect

❌ **Personal Information:**
- Email addresses (unless you contact us via email)
- Real names
- Payment information (extension is free)

❌ **Browsing History:**
- Websites you visit
- YouTube videos you watch (except currently monitored stream)
- Twitch channels you visit (except currently monitored stream)

❌ **Analytics:**
- No Google Analytics
- No telemetry or usage tracking
- No A/B testing or experiments

❌ **Cookies:**
- No tracking cookies
- No advertising identifiers

---

## How We Use Your Information

### YouTube API Usage

**Data Accessed:**
- Live chat messages from streams you explicitly connect to
- Your YouTube channel information (name, ID)
- Live stream metadata (title, status, chat ID)

**Actions Performed:**
- Retrieve chat messages (`liveChatMessages.list`)
- Delete messages you choose to remove (`liveChatMessages.delete`)
- Ban/timeout users you moderate (`liveChatBans.insert`)
- Get stream information (`videos.list`)
- Search for live streams (`search.list`)

**Compliance:**
- We use only official YouTube Data API v3
- We never scrape, reverse-engineer, or access undocumented APIs
- We respect YouTube's Terms of Service and API quota limits
- We display chat messages only to authenticated stream owner/moderator

---

### Twitch API Usage

**Data Accessed:**
- IRC chat messages from streams you connect to
- Your Twitch username and user ID
- Channel information

**Actions Performed:**
- Connect to Twitch IRC WebSocket
- Receive real-time chat messages
- Display messages in Twitch dashboard

**Compliance:**
- Extension is for personal monitoring only (not public stream overlays)
- We respect Twitch Terms of Service
- No automated messaging or spam

---

## Data Storage & Security

### Local Storage Only

All data is stored exclusively in:
- **`chrome.storage.local`** - Encrypted by Chrome browser
- **In-memory JavaScript** - Cleared when extension closes
- **Browser console logs** - Local only, not transmitted

**Encryption:**
- Chrome automatically encrypts `chrome.storage.local`
- We do not implement additional encryption (not needed for local-only storage)

**Access Control:**
- Only Twitube extension can access its stored data
- Other extensions cannot access our data
- Web pages cannot access our data

---

### No External Servers

**We do not operate any servers.** Therefore:
- No data breaches from server hacks
- No cloud storage vulnerabilities
- No third-party data processors
- No government data requests (we have no data to provide)

---

### Third-Party API Calls

**Twitube makes API calls to:**
1. **YouTube Data API v3** (`googleapis.com`)
   - Secured with OAuth 2.0 authentication
   - HTTPS encrypted
   - Quota-limited to prevent abuse

2. **Twitch IRC** (`wss://irc-ws.chat.twitch.tv`)
   - WebSocket connection
   - OAuth token authentication
   - Real-time chat messages only

**These are the ONLY external connections the extension makes.**

---

## Your Rights & Controls

### Access Your Data

**To view stored data:**
1. Open Chrome DevTools (F12)
2. Go to **Application** tab → **Storage** → **Local Storage**
3. Find `chrome-extension://[extension-id]`
4. View all stored keys/values

---

### Delete Your Data

**To delete all data:**

**Option 1 - Uninstall Extension:**
1. Go to `chrome://extensions`
2. Find "Twitube"
3. Click "Remove"
4. Confirm deletion

**Option 2 - Manual Cleanup:**
1. Click "Sign Out" for YouTube
2. Click "Sign Out" for Twitch
3. Stop all monitoring
4. Close popup
5. Reload extension (reloads clear in-memory data)

---

### Revoke OAuth Access

**YouTube:**
1. Visit https://myaccount.google.com/permissions
2. Find "Twitube" or your OAuth app name
3. Click "Remove Access"

**Twitch:**
1. Visit https://www.twitch.tv/settings/connections
2. Find "Twitube"
3. Click "Disconnect"

---

## Data Retention

| Data Type | Retention Period | Reason |
|-----------|-----------------|--------|
| OAuth Tokens | Until you sign out or uninstall | Enable authenticated API access |
| Chat Messages | Max 30 minutes | Performance caching |
| Presets | Until you delete or uninstall | Convenience |
| Quota Usage | Until midnight PT (daily reset) | API quota tracking |
| Error Logs | Until browser/tab closed | Debugging |

**Automatic Deletion Triggers:**
- Extension uninstall
- Browser cache clear
- Session end (tab/window closed)
- 30 minutes of inactivity

---

## Children's Privacy

Twitube is **not directed at children under 13** (or applicable minimum age in your jurisdiction).

We do not knowingly collect data from children. If you are a parent/guardian and believe your child has used this extension, please contact us and we will provide guidance on data deletion (though we collect no data to delete).

**YouTube & Twitch Age Requirements:**
- YouTube: 13+ (or higher in some countries)
- Twitch: 13+ (or higher in some countries)

By using Twitube, you confirm you meet the age requirements of both platforms.

---

## Changes to This Policy

We may update this Privacy Policy to reflect:
- New features
- Legal requirements
- Security improvements
- User feedback

**Notification Method:**
- Updated "Last Updated" date at top of this document
- Changelog in GitHub repository
- Chrome Web Store extension description

**Your Consent:**
- Continued use of extension after updates = acceptance of new policy
- If you disagree, uninstall the extension

---

## Third-Party Services

### YouTube (Google LLC)

**Their Privacy Policy:** https://policies.google.com/privacy

**Data They Collect:**
- Your YouTube account information
- Videos you watch and streams you monitor
- Chat messages you send
- OAuth consent and permissions

**We have no control over Google's data practices.** Please review their privacy policy separately.

---

### Twitch (Twitch Interactive, Inc.)

**Their Privacy Policy:** https://www.twitch.tv/p/legal/privacy-notice/

**Data They Collect:**
- Your Twitch account information
- Channels you visit and chat messages you send
- OAuth consent and permissions

**We have no control over Twitch's data practices.** Please review their privacy policy separately.

---

## Compliance

### GDPR (EU Users)

If you are in the European Union, you have rights under GDPR:

**Right to Access:** View all data stored by extension (see "Access Your Data" above)

**Right to Deletion:** Delete all data by uninstalling extension

**Right to Portability:** Export data via Chrome DevTools → Storage tab

**Right to Rectification:** Modify presets and settings in extension popup

**Data Controller:** @Amoner (individual developer, not a company)

**Legal Basis for Processing:**
- **Consent:** You authorize OAuth access to YouTube/Twitch
- **Legitimate Interest:** Providing the service you requested (chat monitoring)

**Data Protection Officer:** Not applicable (individual developer, not required)

---

### CCPA (California Users)

If you are in California, you have rights under CCPA:

**Right to Know:** We collect OAuth tokens and chat messages (detailed above)

**Right to Delete:** Uninstall extension to delete all data

**Right to Opt-Out of Sale:** We do not sell your data (never have, never will)

**Non-Discrimination:** You cannot be discriminated against for exercising rights

---

### Brazil LGPD

If you are in Brazil, you have rights under LGPD similar to GDPR.

**Data Controller:** @Amoner

**Legal Basis:** Consent and legitimate interest

**International Transfer:** No data transfer (all local)

---

## Security Measures

### What We Do

✅ **OAuth 2.0 Authentication** - Industry-standard security
✅ **HTTPS Only** - All API calls encrypted in transit
✅ **Local Storage** - No cloud storage vulnerabilities
✅ **No Logging to External Services** - Can't leak what we don't collect
✅ **Minimal Permissions** - Only request necessary Chrome permissions
✅ **Code Review** - Available on request for security audit
✅ **Regular Updates** - Security patches and dependency updates

### What You Should Do

✅ **Keep Chrome Updated** - Ensure latest security patches
✅ **Use Strong Passwords** - Protect your YouTube/Twitch accounts
✅ **Review OAuth Permissions** - Understand what you authorize
✅ **Uninstall if Unused** - Remove extension if no longer needed
✅ **Report Security Issues** - Contact us if you find vulnerabilities

---

## Data Breach Notification

**If a data breach occurs:**

Because we store no data on servers, a "data breach" would require:
1. Your computer being compromised (malware, physical access)
2. Chrome browser exploit (would affect all extensions)
3. YouTube/Twitch API compromise (their responsibility)

**In the unlikely event of extension vulnerability:**
1. We will publish notice on GitHub repository
2. Release patched version immediately
3. Recommend users update extension
4. Notify affected users if contact information available

**Reporting Period:** Within 72 hours of discovery (GDPR requirement)

---

## Contact Us

**For privacy-related questions:**
- **GitHub Issues:** https://github.com/Amoner/twitube-docs/issues
- **Email:** [Add if comfortable providing]

**Please include:**
- Your Chrome version
- Extension version (found in popup footer)
- Detailed description of privacy concern

**Response Time:** Within 7 business days

---

## Consent

By installing and using Twitube, you consent to:
- This Privacy Policy
- Collection and use of data as described
- OAuth authorization for YouTube and Twitch APIs

**You can withdraw consent anytime by:**
1. Signing out of YouTube/Twitch
2. Revoking OAuth permissions
3. Uninstalling the extension

---

## Disclaimer

Twitube is provided "as is" without warranties. We are not responsible for:
- Data loss due to browser crashes or user error
- YouTube/Twitch API changes or outages
- Third-party data practices (YouTube, Twitch, Google)
- Misuse of extension for Terms of Service violations

**Use at your own risk.** Always back up important data.

---

## Attribution

This privacy policy was created in compliance with:
- GDPR (EU General Data Protection Regulation)
- CCPA (California Consumer Privacy Act)
- LGPD (Brazil Lei Geral de Proteção de Dados)
- Chrome Web Store Developer Program Policies
- YouTube API Terms of Service
- Twitch Developer Services Agreement

---

**Summary:** We collect minimal data, store it locally, never share it, and give you full control. Your privacy is our priority.

---

**Developer:** @Amoner
**Last Updated:** January 2025
**Version:** 1.0
**Effective Date:** January 2025
