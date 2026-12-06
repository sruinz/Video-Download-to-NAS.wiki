# Video Download to NAS - Comprehensive Wiki

[한국어](Home_ko) | **English**

> This document is a comprehensive guide explaining all features and usage of the VDTN (Video Download to NAS) project.

## 📑 Table of Contents

1. [Project Overview](#project-overview)
2. [Core Features](#core-features)
3. [User Authentication & Permissions](#user-authentication--permissions)
4. [Video Download](#video-download)
5. [File Management](#file-management)
6. [File Sharing](#file-sharing)
7. [SSO Authentication](#sso-authentication)
8. [API Token Authentication](#api-token-authentication)
9. [Telegram Bot Integration](#telegram-bot-integration)
10. [Browser Extension](#browser-extension)
11. [Update Notifications](#update-notifications)
12. [Admin Features](#admin-features)
13. [Settings & Configuration](#settings--configuration)
14. [Troubleshooting](#troubleshooting)
15. [API Documentation](#api-documentation)

---

## Project Overview

### Introduction

Video Download to NAS (VDTN) is a self-hosted media archiving tool based on yt-dlp. It can download videos, audio, and subtitles from over 1000 online platforms and provides a beautiful dark theme UI.

### Key Features

- 🎥 **1000+ Sites Support**: YouTube, Vimeo, Twitch, and various platforms
- 🎨 **Modern UI**: Intuitive interface based on dark theme
- 🔐 **Strong Security**: JWT authentication, SSO integration, API tokens
- 📱 **Responsive Design**: Mobile, tablet, desktop support
- 🤖 **Telegram Bot**: Download directly from messenger
- 🔌 **Extension**: One-click download from browser
- 🌐 **Multi-language**: Korean, English
- 🐳 **Docker Deployment**: Easy installation and management

### Technology Stack

**Backend:**
- FastAPI (Python 3.9+)
- SQLAlchemy + SQLite
- yt-dlp
- JWT Authentication
- WebSocket

**Frontend:**
- React 18
- Vite
- TailwindCSS
- Lucide Icons
- react-i18next

**Deployment:**
- Docker & Docker Compose
- Nginx
- Synology NAS optimized


---

## Core Features

### 1. Video Download

#### Supported Formats
- **Video**: best, 2160p, 1440p, 1080p, 720p, 480p, 360p, 240p, 144p
- **Audio**: M4A, MP3
- **Subtitles**: SRT, VTT (Korean, English, Japanese)

#### Download Methods
1. **Web UI**: Enter URL and select resolution
2. **Browser Extension**: One-click from video page
3. **Telegram Bot**: Send URL from messenger
4. **REST API**: Programmatic download

#### Download Options
- Resolution selection
- Audio-only extraction
- Subtitle download (multi-language)
- Automatic thumbnail generation
- Metadata storage

### 2. Real-time Progress

#### WebSocket-based Updates
- Download progress (%)
- Download speed (MB/s)
- Estimated time (ETA)
- File size
- Current status (queued, downloading, completed, failed)

#### Download Queue
- Multiple simultaneous downloads
- Queue order check
- Individual download cancellation
- Retry on failure

### 3. File Library

#### File Management
- Grid view with thumbnails
- Search and filtering
- Sorting (date, name, size)
- Pagination

#### File Operations
- Download
- Delete
- Create share link
- Publish to public board
- Play with video player
- View detailed metadata

### 4. File Sharing

#### Share Links
- Unique URL generation
- Password protection (optional)
- Expiration time setting
- Access count limit
- Share link management

#### Public Board
- Public file posting
- Thumbnail display
- Download counter


---

## User Authentication & Permissions

### Authentication Methods

#### 1. Local Authentication (Username/Password)
- Traditional username/password method
- Password protection with bcrypt hashing
- Password change feature
- Display name setting (30-day cooldown)

#### 2. SSO (Single Sign-On)
- Google OAuth2
- Microsoft/Azure AD
- GitHub
- Synology DSM
- Authentik
- Generic OIDC

#### 3. API Tokens
- Authentication without password
- For browser extensions/Telegram bots
- Maximum 10 per user
- Individual management and revocation

### User Roles

#### Super Admin
- System settings management
- All user management
- SSO configuration
- Telegram bot management
- Permission grant/revoke

#### Admin
- User management
- File management
- Share link management
- Statistics viewing

#### User
- Video download
- File management (own files only)
- Share link creation
- Account settings

#### Guest
- Public board viewing
- Share link access
- Limited downloads

### Permission System

#### Granular Permissions
- `can_download`: Download permission
- `can_delete`: File deletion permission
- `can_share`: Share link creation permission
- `can_use_telegram_bot`: Telegram bot usage permission
- `can_manage_users`: User management permission

#### Permission Management
- Admin sets individual user permissions
- Role-based default permissions
- Permission changes apply immediately


---

## Video Download

### Download from Web UI

#### Basic Usage
1. Access main page after login
2. Paste video URL in input field
3. Select resolution (dropdown)
4. Click "Download" button
5. Check real-time progress

#### Advanced Options
- **Audio Extraction**: Select `audio-m4a` or `audio-mp3`
- **Subtitle Download**: Select `srt|ko`, `vtt|en`, etc.
- **Best Quality**: Select `best` (automatically highest quality)

### Supported Sites

#### Major Platforms
- YouTube
- Vimeo
- Twitch
- Facebook
- Instagram
- Twitter/X
- TikTok
- Dailymotion
- SoundCloud
- 1000+ other sites

#### Check Method
```bash
# List of yt-dlp supported sites
yt-dlp --list-extractors
```

### Download Limits

#### Rate Limiting
Rate limits can be configured in Settings > Download Settings:
- Super Admin: Unlimited
- Admin: Configurable (default 120/min)
- User: Configurable (default 60/min)
- Guest: Configurable (default 30/min)

#### Storage Quota
- Per-user storage quota can be set by administrators
- Disk space check before download
- Quota enforcement

### Download Failure Handling

#### Common Errors
1. **URL Error**: Unsupported site
2. **Network Error**: Connection failure, timeout
3. **Permission Error**: Private video, region restriction
4. **Format Error**: Requested resolution unavailable

#### Solutions
- Check URL
- Check network connection
- Try different resolution
- Use VPN (for region restrictions)
- Check logs


---

## SSO Authentication

### Supported Providers

#### 1. Google OAuth2
**Setup:**
1. Access [Google Cloud Console](https://console.cloud.google.com/)
2. Create project
3. Create OAuth 2.0 Client ID
4. Add authorized redirect URI: `http://your-nas-ip:3000/api/sso/google/callback`
5. Copy Client ID and Client Secret
6. Enter in VDTN SSO settings

#### 2. Microsoft/Azure AD
**Setup:**
1. Access [Azure Portal](https://portal.azure.com/)
2. Azure AD > App registrations
3. Create new registration
4. Add redirect URI: `http://your-nas-ip:3000/api/sso/microsoft/callback`
5. Create client secret
6. Copy Application (client) ID and secret
7. Enter in VDTN SSO settings

#### 3. GitHub
**Setup:**
1. GitHub Settings > Developer settings > OAuth Apps
2. Click New OAuth App
3. Authorization callback URL: `http://your-nas-ip:3000/api/sso/github/callback`
4. Copy Client ID and Client Secret
5. Enter in VDTN SSO settings

#### 4. Synology DSM
**Setup:**
1. DSM > Control Panel > Application Portal > Application
2. Create new application
3. Configure OAuth 2.0
4. Add redirect URI
5. Copy Client ID and Secret
6. Enter in VDTN SSO settings

#### 5. Authentik
**Setup:**
1. Access Authentik Admin
2. Applications > Providers > Create
3. Select OAuth2/OpenID Provider
4. Configure Redirect URIs
5. Copy Client ID and Secret
6. Enter in VDTN SSO settings

#### 6. Generic OIDC
**Setup:**
1. Check OIDC provider's Discovery URL
2. Create Client ID and Secret
3. Configure Redirect URI
4. Enter all information in VDTN SSO settings

### Using SSO

#### First Login
1. Click SSO provider button on login page
2. Redirect to provider login page
3. Return to VDTN after authentication
4. Account automatically created (email-based)

#### Link Existing Account
1. Login with local account
2. Account Settings > SSO Accounts tab
3. Select provider to link
4. Complete authentication
5. Can use both methods afterwards

### Administrator Recovery Login (1.1.8-2)

When local login is disabled, access the NAS directly through an internal IP over HTTP, such as `http://192.168.0.11:3000`, to display the administrator recovery button. Only a super administrator can use this login. Internal IPv6, loopback, and link-local IP addresses are also supported; HTTPS, domain names, and reverse-proxy access do not enable recovery login.

The backend enforces the same restriction on password authentication through `/api/login` and `/rest`. SSO and API token authentication remain available. If local login is enabled, existing password login behavior is retained. Internal recovery remains available even if SSO providers cannot be loaded.

Update the backend and frontend together. The reverse proxy must preserve the original Host and forwarding headers. See the [Administrator recovery login guide](https://github.com/sruinz/Video-Download-to-NAS/blob/main/Video-Download-to-NAS/LOCAL_LOGIN_RECOVERY.md) for configuration and access limitations.

### SSO Security

#### Security Features
- CSRF prevention with state parameter
- HTTPS communication (production)
- Encrypted Client Secret storage
- Email verification
- Session management

#### Precautions
- Check SSO provider security settings
- Set redirect URI accurately
- Do not expose Client Secret
- Regular token refresh


---

## API Token Authentication

### What is API Token?

API tokens are a secure authentication method that can be used instead of passwords. Especially useful for external applications like browser extensions or Telegram bots.

### Benefits

- ✅ **More Secure**: No password exposure risk
- ✅ **SSO Compatible**: Works with Google, Microsoft accounts
- ✅ **Individual Management**: Create tokens per app
- ✅ **Easy Revocation**: Revoke tokens without changing password
- ✅ **Usage Tracking**: Check last used time

### Token Creation

#### Create from Web UI
1. Click profile icon after login
2. Select "Account Settings"
3. Click "API Tokens" tab
4. Click "Generate New Token" button
5. Enter token name (e.g., "Chrome Extension", "Telegram Bot")
6. Copy generated token (shown only once!)

#### Token Format
```
vdtn_abc123def456ghi789jkl012mno345pqr678stu901vwx234yz
```
- Prefix: `vdtn_`
- Length: 32+ characters
- Characters: Random alphanumeric

### Using Tokens

#### Config URL (Easiest)
```
http://your-nas-ip:3000#vdtn_abc123...
```
Just paste this URL into your browser extension or Telegram bot settings.

#### Authorization Header
```http
GET /api/files
Authorization: Bearer vdtn_abc123...
```

#### Request Body
```json
{
  "url": "https://example.com/video/...",
  "token": "vdtn_abc123..."
}
```

### Token Management

#### Check Token List
- Account Settings > API Tokens tab
- Display name, creation date, last used date for each token
- Display masked token value (e.g., `vdtn_abc...xyz`)

#### Revoke Token
1. Find token to delete in token list
2. Click "Delete" button
3. Confirm
4. Immediately invalidated

#### Token Limits
- Maximum 10 per user
- No expiration (manual revocation required)
- Rate limiting applied

### Security Best Practices

#### DO ✅
- Keep tokens safe like passwords
- Use different tokens per app
- Delete unused tokens immediately
- Rotate tokens regularly (every 3-6 months)
- Use descriptive names

#### DON'T ❌
- Commit tokens to public repositories
- Share tokens with others
- Use same token for all apps
- Store tokens in plain text
- Leave tokens when suspicious activity occurs


---

## Telegram Bot Integration

### Overview

VDTN integrates personal Telegram bots to download videos directly from messenger. Each user can set up and manage their own bot.

### Bot Creation

#### Create Bot with BotFather
1. Search [@BotFather](https://t.me/botfather) in Telegram
2. Enter `/newbot` command
3. Enter bot name (e.g., "My VDTN Bot")
4. Enter bot username (e.g., "my_vdtn_bot")
5. Copy bot token (e.g., `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`)

### Bot Setup

#### Configure Bot in VDTN
1. Open account settings after login
2. Click "Telegram Bot" tab
3. Paste bot token
4. Select bot mode:
   - **Button Mode**: Display resolution selection buttons
   - **Best Mode**: Automatically download highest quality
   - **MP3 Mode**: Automatically extract MP3 audio
5. Notification settings:
   - Download completion notification
   - Progress notifications (25%, 50%, 75%)
6. Click "Save and Start" button

#### Test Bot
1. Click "Test" button
2. Check bot connection
3. Start conversation with bot in Telegram (`/start`)

### Using Bot

#### Button Mode
1. Send video URL to bot in Telegram
2. Bot displays resolution selection buttons
3. Click desired resolution button
4. Download starts
5. Receive completion notification

#### Best Mode
1. Send video URL to bot in Telegram
2. Automatically starts downloading highest quality
3. Receive completion notification

#### MP3 Mode
1. Send video URL to bot in Telegram
2. Automatically starts extracting MP3 audio
3. Receive completion notification

### Bot Management

#### Check Bot Status
- Running / Stopped / Error
- Last activity time
- Total downloads
- Total messages

#### Bot Control
- **Start**: Run bot
- **Stop**: Stop bot
- **Restart**: Restart bot
- **Delete**: Delete bot settings

#### Change Bot Mode
1. Account Settings > Telegram Bot
2. Select new mode
3. Click "Save"
4. Bot automatically restarts

### Notification Settings

#### Download Completion Notification
```
✅ Download Complete!

File: video_title.mp4
Size: 125.3 MB
Resolution: 1080p
```

#### Progress Notification
```
⏳ Downloading... 25%

File: video_title.mp4
Speed: 5.2 MB/s
Time remaining: 2m 30s
```

#### Download Failure Notification
```
❌ Download Failed

Error: Video not found
Please check URL
```

### Admin Features

#### Manage All Bots (Super Admin)
1. Settings > Telegram Bot Management
2. Check all users' bot list
3. Stop individual bots (admins can only stop)
4. Check bot statistics

**Note:** Admins can only stop bots. Starting/restarting/deleting bots can only be done by each user in their own account settings.

#### Grant Permissions
1. User Management > Select user
2. Edit permissions
3. Grant/revoke "Use Telegram Bot" permission

### Troubleshooting

#### Bot Not Responding
- Check bot status (running)
- Check bot token
- Restart bot
- Check logs

#### Download Failure
- Check URL
- Check network connection
- Check API token
- Check permissions

#### No Notifications
- Check notification settings
- Check Telegram notification settings
- Start conversation with bot (`/start`)


---

## Browser Extension

### Installation

#### Chrome/Edge
1. Install from store:
   - [Chrome Web Store](https://chromewebstore.google.com/detail/video-download-to-nas/fchehlladkkanoekpjffcfffpfbdaalj)
   - [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/video-download-to-nas/idefjkbcbhgokgenjingeleopmficace)
2. Or search "Video Download to NAS" in your browser's extension store
3. Click "Add" button
4. Installation complete

### Setup

#### Method 1: Config URL (Recommended)
1. Generate API token in VDTN web UI
2. Copy "Config URL"
3. Right-click extension icon > Options
4. Paste Config URL
5. Save

#### Method 2: API Token
1. Generate API token in VDTN web UI
2. Open extension options
3. Configure:
   - **Authentication Method**: API Token
   - **REST API URL**: `http://your-nas-ip:8000/rest`
   - **API Token**: Paste generated token
4. Save

#### Method 3: Username/Password (Legacy)
1. Open extension options
2. Configure:
   - **Authentication Method**: Username/Password
   - **REST API URL**: `http://your-nas-ip:8000/rest`
   - **Username**: Your username
   - **Password**: Your password
3. Save

### Usage

#### Download Video
1. Play video on YouTube or other supported sites
2. Click extension icon
3. Select resolution
4. Click "Download" button
5. Download starts on NAS

#### Quick Download
- Right-click extension icon
- Select "Download Best Quality"
- Download starts immediately

### Supported Sites

Extension works on all sites supported by yt-dlp:
- YouTube
- Vimeo
- Twitch
- Facebook
- Instagram
- Twitter/X
- TikTok
- 1000+ other sites

### Troubleshooting

#### Extension Not Working
- Check settings (REST API URL, authentication info)
- Check NAS accessibility
- Check browser console (F12)
- Reinstall extension

#### Download Failure
- Check login status
- Check permissions
- Check network connection
- Check CORS settings


---

## File Management

### Library View

#### Sorting
- Date (newest/oldest)
- Name (alphabetical/reverse)
- Size (largest/smallest)

#### Filtering
- Videos only
- Audio only
- Subtitles only
- Date range

#### Search
- Filename search
- Real-time search
- Case-insensitive

#### Fractional Duration Recovery (1.1.9)
Some download sources report a media duration with a fractional second. Version 1.1.9 stores new durations as whole seconds and repairs existing fractional duration records when the backend starts. If a library was previously empty because of this issue, restart the backend; do not re-download files or run library sync.

### Download Folder Organization

#### Folder Organization Options

VDTN provides folder organization features to automatically organize downloaded files.

**Settings Location:**
1. Click profile icon after login
2. Select "Account Settings"
3. Click "Download Folder Organization" tab

#### Organization Modes

**1. Root**
```
downloads/username/
├── video1.mp4
├── video2.mp4
└── audio.mp3
```
- Save all files directly under user folder
- Simplest structure
- May become difficult to manage with many files

**2. Date**
```
downloads/username/
├── 2025-12-04/
│   ├── video1.mp4
│   └── video2.mp4
└── 2025-12-05/
    └── audio.mp3
```
- Create folders by download date
- Organize files chronologically
- Easy to find files from specific dates

**3. Site**
```
downloads/username/
├── site_a/
│   ├── video1.mp4
│   └── video2.mp4
├── site_b/
│   └── video3.mp4
└── site_c/
    └── audio.mp3
```
- Create folders by source site
- Classify files by site
- Easy to find files from specific sites

**4. Date + Site**
```
downloads/username/
├── 2025-12-04/
│   ├── site_a/
│   │   ├── video1.mp4
│   │   └── video2.mp4
│   └── site_b/
│       └── video3.mp4
└── 2025-12-05/
    └── site_c/
        └── audio.mp3
```
- Create site folders within date folders
- Most systematic structure
- Searchable by both date and site

**5. Site + Date**
```
downloads/username/
├── site_a/
│   ├── 2025-12-04/
│   │   ├── video1.mp4
│   │   └── video2.mp4
│   └── 2025-12-05/
│       └── video3.mp4
└── site_c/
    └── 2025-12-05/
        └── audio.mp3
```
- Create date folders within site folders
- Site-centric organization
- Easy to check chronological files for specific sites

#### Configuration Steps

**Step 1: Select Base Organization**
- Root
- Date
- Site
- Combination

**Step 2: Select Combination Mode (if Combination selected)**
- Date + Site
- Site + Date

**Save:**
- Click "Save" button
- Settings applied immediately
- New structure applied to subsequent downloads

#### Important Notes

**Existing Files:**
- Folder organization changes apply only to **newly downloaded files**
- Already downloaded files are not moved
- Manual reorganization needed for existing files

**Telegram Bot:**
- Files downloaded via Telegram bot follow same folder organization
- Works independently from bot settings
- Follows per-user folder organization settings

**File Search:**
- VDTN library displays all files regardless of folder structure
- Search and filtering functions work normally
- Actual file paths stored in database

#### Recommendations

**Few Files (< 100):**
- Root or Date recommended
- Simple structure for quick access

**Many Files (> 100):**
- Date + Site or Site + Date recommended
- Systematic organization for easy management

**Specific Site Focus:**
- Site or Site + Date recommended
- Site-centric classification

**Chronological Organization:**
- Date or Date + Site recommended
- Organization by timeline

### File Operations

#### Rename
1. Select file
2. Click "Rename" button (pencil icon)
3. Enter new filename
4. File extension is automatically preserved
5. Confirm
6. File renamed on disk and database

**Security Features:**
- Path traversal prevention
- Invalid character filtering
- Duplicate filename detection
- User permission check

**Thumbnail Synchronization:**
- Thumbnail automatically renamed when file is renamed
- Thumbnail filename stays synchronized with original filename
- Supports all image formats (jpg, png, webp, etc.)

#### Download
1. Select file
2. Click "Download" button
3. Browser download starts

#### Delete
1. Select file
2. Click "Delete" button
3. Confirm
4. File and thumbnail deleted

#### Share
1. Select file
2. Click "Share" button
3. Share settings:
   - Password (optional)
   - Expiration time (optional)
   - Access limit (optional)
4. Generate share link
5. Copy link

#### Public Publish
1. Select file
2. Click "Publish Publicly" button
3. Confirm
4. Display on public board

#### View Metadata
1. Select file
2. Click "Info" button (ℹ️ icon)
3. View detailed metadata modal:
   - Resolution (e.g., 1080p, 720p)
   - Video codec (e.g., H.264, VP9)
   - Audio codec (e.g., AAC, Opus)
   - Bitrate (e.g., 2.5 Mbps)
   - Framerate (e.g., 30 fps, 60 fps)
   - File size
   - Duration
   - Download date

**Note:** Metadata is automatically extracted during download and stored in the database. For vertical videos (e.g., 1080x1920), the resolution is displayed as the smaller dimension (1080p).

### Video Player

#### Features
- HTML5 video player
- Play/Pause
- Volume control
- Fullscreen
- Seek bar
- Subtitle support (planned)

#### Supported Formats
- MP4
- WebM
- MKV (if browser supports)

### Storage Management

#### Storage Information
- Total usage
- Usage per user
- File count
- Average file size

#### Storage Cleanup
- Delete old files
- Check duplicate files
- Clean large files
- Regenerate thumbnails


---

## File Sharing

### Create Share Link

#### Basic Sharing
1. Select file from file library
2. Click "Share" button
3. Click "Create Share Link"
4. Link automatically generated
5. Copy link

#### Advanced Settings
- **Password Protection**: Require password on access
- **Expiration Time**: 24 hours, 7 days, 30 days, unlimited
- **Access Limit**: Maximum download count
- **Description**: Share link description

### Share Link Management

#### Link List
1. Settings > Share Link Management
2. Check all share links
3. Information for each link:
   - Filename
   - Creation date
   - Expiration date
   - Access count
   - Status (active/expired)

#### View Link Details
1. Select from link list
2. View link information
3. Check access statistics

#### Delete Link
1. Select from link list
2. Click "Delete" button
3. Confirm
4. Immediately invalidated

### Using Share Links

#### Access Method
```
http://your-nas-ip:3000/share/{share_id}
```

#### Password-Protected Link
1. Access link
2. Enter password
3. Confirm
4. Download file

#### Expired Link
- "Link has expired" message displayed
- Need to contact file owner

### Public Board

#### Publish File
1. Select file
2. Click "Publish Publicly" button
3. Confirm
4. Display on public board

#### Access Board
```
http://your-nas-ip:3000/public
```

#### Board Features
- Thumbnail display
- File download
- Search and filtering
- Pagination

#### Unpublish
1. Select file from file library
2. Click "Unpublish" button
3. Confirm
4. Remove from board

### Share Statistics

#### Access Log
- Access time
- IP address
- User Agent
- Download status

#### Check Statistics
1. Share Link Management
2. Select link
3. Click "Statistics" button
4. Check access log


---

## Admin Features

### User Management

#### User List
1. Settings > User Management
2. Check all users
3. Information for each user:
   - Username
   - Email
   - Role
   - Registration date
   - Last login
   - Status



#### Edit User
1. Select user
2. Click "Edit" button
3. Modify information:
   - Email
   - Role
   - Permissions
4. Save

#### Delete User
1. Select user
2. Click "Delete" button
3. Confirm
4. User and files deleted

#### Reset Password
1. Select user
2. Click "Change Password" button
3. Enter new password
4. Save

### Permission Management

#### Permissions by Role
**Super Admin:**
- All permissions
- System settings
- SSO configuration
- User management

**Admin:**
- User management
- File management
- Share link management
- Statistics viewing

**User:**
- Download
- File management (own)
- Share link creation

**Guest:**
- Public board viewing
- Share link access

#### Individual Permission Settings
1. Select user
2. Click "Edit Permissions" button
3. Select/deselect permission checkboxes:
   - Download permission
   - Delete permission
   - Share permission
   - Telegram bot permission
4. Save

### System Settings

#### General Settings
- Default language
- Timezone
- Log level

#### Authentication Settings
- Allow registration
- Allow local login
- Default role
- Session expiration time

#### Role Permissions Settings
1. Settings > Role Permissions
2. Select role (Super Admin, Admin, User, Guest)
3. Configure default permissions for each role:
   - Download permission
   - Delete permission
   - Share permission
   - Telegram bot permission
   - User management permission
4. Save changes (applies to all users with that role)

#### Library Synchronization
- Manual sync feature: Register files from user folders to DB
- Sync all users or select individual users

#### Download Settings
1. Settings > Download Settings
2. Configure rate limiting per role:
   - Super Admin: Unlimited
   - Admin: Configurable (default 120/min)
   - User: Configurable (default 60/min)
   - Guest: Configurable (default 30/min)
3. Set storage quota per user
4. Configure storage path

#### SSO Settings
1. Settings > SSO Settings
2. Select provider (Google, Microsoft, GitHub, etc.)
3. Toggle activation
4. Enter Client ID
5. Enter Client Secret
6. Save

#### Telegram Bot Management (Super Admin)
1. Settings > Telegram Bot Management
2. View all users' bots
3. Monitor bot status and statistics
4. Stop individual bots (admins can only stop, start is user-only)
5. View bot activity logs

### Statistics & Monitoring

#### System Statistics
- Total users
- Total downloads
- Total file size
- Disk usage

#### User Statistics
- Downloads per user
- Storage usage per user
- Active users
- Inactive users

#### Download Statistics
- Daily downloads
- Popular sites
- Average file size
- Failure rate




---

## Update Notifications

### Automatic Update Check

#### How It Works
- Check Docker Hub on system start
- Automatic check every 24 hours
- Compare new image digest
- Notify when update detected

#### Check Target
- Docker Hub's latest tag
- Currently running image digest
- Version information

### Update Banner

#### Display Conditions
- New version detected
- Super Admin or Admin role
- Banner not closed

#### Banner Content
- "New version available" message
- Update guide link
- Close button (X)

#### Banner Position
- Top of screen (very top, above all content)
- Fixed position
- Dismissible with close button

### Update Method

#### Docker Compose Update
```bash
# 1. Stop containers
cd /volume1/docker/video-download-to-nas
sudo docker-compose down

# 2. Download latest images
sudo docker-compose pull

# 3. Restart containers
sudo docker-compose up -d

# 4. Check logs
sudo docker-compose logs -f
```

#### Manual Update
```bash
# 1. Download images
sudo docker pull your-registry/vdtn-backend:latest
sudo docker pull your-registry/vdtn-frontend:latest

# 2. Recreate containers
sudo docker-compose up -d --force-recreate

# 3. Clean old images
sudo docker image prune -f
```

### Version Check

#### Check Current Version
- Version display in footer
- Check `VERSION` file

#### Update Availability Notification
- Automatic check every 24 hours
- Update available badge in footer
- Update banner at top of screen (for admins)

### Update Guide

For detailed update guide, refer to:
https://svrforum.com/article_series/dispArticle_seriesView?series_id=8


---

## Settings & Configuration

### Environment Variables

#### Required Settings
```env
# Security (MUST CHANGE!)
# JWT secret key for token generation and validation
JWT_SECRET=your-super-secret-jwt-key-change-me

# CORS (Cross-Origin Resource Sharing)
# Set to your domain in production, or * for all origins
ALLOWED_ORIGINS=*
```

#### SSO Settings (Required when using SSO)
```env
# SSO encryption key - For encrypting SSO Client Secrets
# Must be exactly 32 characters long
SSO_ENCRYPTION_KEY=your-sso-encryption-key-32-chars
```

#### Environment Variable Descriptions

**JWT_SECRET**
- Purpose: Secret key for JWT token generation and validation
- Security: MUST be changed from default value
- Format: Any random string (recommended 32+ characters)
- Example: `openssl rand -hex 32`

**ALLOWED_ORIGINS**
- Purpose: CORS (Cross-Origin Resource Sharing) configuration
- Development: Use `*` to allow all origins
- Production: Set to your specific domain (e.g., `https://vdtn.example.com`)
- Multiple origins: Separate with commas (e.g., `http://localhost:3000,https://vdtn.example.com`)

**SSO_ENCRYPTION_KEY**
- Purpose: Encrypts SSO provider Client Secrets in database
- Required: Only when using SSO authentication
- Format: Exactly 32 characters
- Example: `openssl rand -hex 16`

**Note:** 
- SSO provider settings (Client ID, Secret, etc.) are managed in the SSO Settings page in the web UI
- Telegram bot settings are managed by each user in their account settings
- Download settings are managed through docker-compose.yml volume mounts

### Docker Compose Configuration

#### Basic Configuration
```yaml
version: '3.8'

services:
  backend:
    image: sruinz/vdtnsvr-backend:latest
    container_name: vdtn-backend
    ports:
      - "8000:8000"
    volumes:
      - /volume1/docker/vdtnsvr/downloads:/app/downloads
      - /volume1/docker/vdtnsvr/data:/app/data
    env_file:
      - .env
    restart: unless-stopped
    networks:
      - vdtn-network

  frontend:
    image: sruinz/vdtnsvr-frontend:latest
    container_name: vdtn-frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
    environment:
      - VITE_API_URL=http://backend:8000
    restart: unless-stopped
    networks:
      - vdtn-network

networks:
  vdtn-network:
    driver: bridge
```

#### Volume Configuration
```yaml
volumes:
  # Database
  - ./data:/app/data
  
  # Download files
  - ./downloads:/app/downloads
  
  # Logs (optional)
  - ./logs:/app/logs
```

#### Resource Limits
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
```

### Network Configuration

#### Port Change
```yaml
services:
  frontend:
    ports:
      - "3001:3000"  # external:internal
```

#### Reverse Proxy (Nginx)
```nginx
server {
    listen 80;
    server_name vdtn.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /ws {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### Database Management

#### Backup
```bash
# SQLite DB backup
sudo cp data/vdtn.db data/vdtn.db.backup-$(date +%Y%m%d)

# Compressed backup
sudo tar -czf vdtn-backup-$(date +%Y%m%d).tar.gz data/ downloads/
```

#### Restore
```bash
# DB restore
sudo cp data/vdtn.db.backup-20240101 data/vdtn.db
sudo docker-compose restart
```

#### Migration
- Automatic migration: Runs automatically on system start
- Manual migration: Run `migrations.py` script

### Log Configuration

#### Log Level
```env
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL
```

#### Log Rotation
```yaml
services:
  backend:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### Proxy Configuration

VDTN supports various proxy protocols for downloading content through proxy servers or VPNs.

#### Supported Proxy Types
- HTTP/HTTPS Proxy
- SOCKS5 Proxy
- Cloudflare WARP
- WireGuard VPN
- OpenVPN
- Other standard proxy protocols

#### Basic Setup

**1. Environment Variable**
```env
# .env file
PROXY=socks5://proxy-server:1080
```

**2. Docker Compose**
```yaml
services:
  backend:
    environment:
      - PROXY=socks5://warp:1080
```

#### Cloudflare WARP Example

```yaml
services:
  warp:
    image: caomingjun/warp:latest
    container_name: warp
    restart: unless-stopped
    ports:
      - "1080:1080"
    networks:
      - warp-net

  backend:
    environment:
      - PROXY=socks5://warp:1080
    networks:
      - vdtn-network
      - warp-net
    depends_on:
      - warp

networks:
  warp-net:
    driver: bridge
```

#### Verification

Check logs to confirm proxy usage:
```bash
docker-compose logs -f backend
# Look for: "[Download] Using proxy: socks5://warp:1080"
```

For detailed setup instructions, see [PROXY_SETUP_GUIDE.md](PROXY_SETUP_GUIDE.md)


---

## Troubleshooting

### Common Issues

#### 1. Login Failure
**Symptom:** "Invalid credentials" error

**Solutions:**
- Check username/password
- Check Caps Lock
- Clear browser cache
- Request password reset from admin

#### 2. Download Failure
**Symptom:** "Download failed" error

**Solutions:**
- Check URL (supported site)
- Check network connection
- Try different resolution
- Check yt-dlp update
- Check logs: `docker-compose logs backend`

#### 3. Files Not Showing
**Symptom:** Library is empty

**Solutions:**
- Check download completion
- Refresh page
- Check filter settings
- Check permissions
- Check database

#### 4. Thumbnails Not Showing
**Symptom:** Broken thumbnail images

**Solutions:**
- Check file path
- Check permissions
- Regenerate thumbnails
- Clear browser cache

#### 5. WebSocket Connection Failure
**Symptom:** No real-time updates

**Solutions:**
- Check network connection
- Check firewall settings
- Check proxy settings
- Check browser console

### Docker-related Issues

#### 1. Container Won't Start
```bash
# Check logs
sudo docker-compose logs

# Force recreate containers
sudo docker-compose down
sudo docker-compose up -d --force-recreate

# Rebuild images
sudo docker-compose build --no-cache
sudo docker-compose up -d
```

#### 2. Port Conflict
```bash
# Check ports in use
sudo netstat -tulpn | grep :3000

# Change port in docker-compose.yml
ports:
  - "3001:3000"
```

#### 3. Disk Space Full
```bash
# Check disk usage
df -h

# Clean Docker
sudo docker system prune -a
sudo docker volume prune

# Clean old download files
cd downloads
find . -type f -mtime +30 -delete
```

#### 4. Out of Memory
```bash
# Check memory usage
free -h

# Add memory limit in docker-compose.yml
services:
  backend:
    mem_limit: 1g
  frontend:
    mem_limit: 512m
```

### SSO-related Issues

#### 1. SSO Login Failure
**Symptom:** "Authentication failed" error

**Solutions:**
- Check Client ID/Secret
- Check Redirect URI
- Check provider settings
- Check logs

#### 2. Email Mismatch
**Symptom:** "Email mismatch" error

**Solutions:**
- Check account email
- Check SSO provider email
- Request email modification from admin

### Telegram Bot Issues

#### 1. Bot Not Responding
**Solutions:**
- Check bot status (running)
- Check bot token
- Restart bot
- Send `/start` command
- Check logs

#### 2. No Download Notifications
**Solutions:**
- Check notification settings
- Check Telegram notification settings
- Start conversation with bot
- Check API token

### Performance Issues

#### 1. Slow Download Speed
**Solutions:**
- Check network speed
- Reduce concurrent downloads
- Check server resources
- Adjust yt-dlp options

#### 2. Slow UI Response
**Solutions:**
- Clear browser cache
- Reduce file count (pagination)
- Optimize database
- Check server resources

### Check Logs

#### Backend Logs
```bash
# Real-time logs
sudo docker-compose logs -f backend

# Last 100 lines
sudo docker-compose logs --tail=100 backend

# Since specific time
sudo docker-compose logs --since 30m backend
```

#### Frontend Logs
```bash
sudo docker-compose logs -f frontend
```

#### Browser Console
- Press F12
- Check Console tab
- Check Network tab


---

## API Documentation

### Authentication

#### Login
```http
POST /api/login
Content-Type: application/json

{
  "id": "username",
  "pw": "password"
}
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "user": {
    "id": 1,
    "username": "username",
    "email": "user@example.com",
    "role": "user"
  }
}
```

#### Register
```http
POST /api/register
Content-Type: application/json

{
  "id": "newuser",
  "pw": "password123",
  "email": "newuser@example.com"
}
```

### Download

#### Start Download (JWT)
```http
POST /api/download
Authorization: Bearer <token>
Content-Type: application/json

{
  "url": "https://example.com/video/...",
  "resolution": "1080p"
}
```

#### Start Download (REST API)
```http
POST /rest
Content-Type: application/json

{
  "url": "https://example.com/video/...",
  "resolution": "1080p",
  "id": "username",
  "pw": "password"
}
```

Or use API token:
```http
POST /rest
Authorization: Bearer vdtn_abc123...
Content-Type: application/json

{
  "url": "https://example.com/video/...",
  "resolution": "1080p"
}
```

#### Check Download Queue
```http
GET /api/downloads/queue
Authorization: Bearer <token>
```

**Response:**
```json
{
  "queue": [
    {
      "id": "abc123",
      "url": "https://example.com/video/...",
      "title": "Video Title",
      "resolution": "1080p",
      "status": "downloading",
      "progress": 45.5,
      "speed": "5.2 MB/s",
      "eta": "2m 30s"
    }
  ]
}
```

### File Management

#### List Files
```http
GET /api/files?page=1&page_size=20&search=keyword
Authorization: Bearer <token>
```

**Response:**
```json
{
  "files": [
    {
      "id": 1,
      "filename": "video.mp4",
      "title": "Video Title",
      "size": 125300000,
      "resolution": "1080p",
      "created_at": "2024-01-01T12:00:00Z",
      "thumbnail": "/thumbnails/video.jpg"
    }
  ],
  "total": 100,
  "page": 1,
  "page_size": 20
}
```

#### Download File
```http
GET /api/files/{file_id}/download
Authorization: Bearer <token>
```

#### Delete File
```http
DELETE /api/files/{file_id}
Authorization: Bearer <token>
```

### Share Links

#### Create Share Link
```http
POST /api/share-links
Authorization: Bearer <token>
Content-Type: application/json

{
  "file_id": 1,
  "password": "optional_password",
  "expires_in_hours": 24,
  "max_downloads": 10
}
```

**Response:**
```json
{
  "share_id": "abc123def456",
  "url": "http://your-nas-ip:3000/share/abc123def456",
  "expires_at": "2024-01-02T12:00:00Z"
}
```

#### List Share Links
```http
GET /api/share-links
Authorization: Bearer <token>
```

#### Delete Share Link
```http
DELETE /api/share-links/{share_id}
Authorization: Bearer <token>
```

### User Management (Admin)

#### List Users
```http
GET /api/admin/users
Authorization: Bearer <token>
```

#### Create User
```http
POST /api/admin/users
Authorization: Bearer <token>
Content-Type: application/json

{
  "username": "newuser",
  "email": "newuser@example.com",
  "password": "password123",
  "role": "user"
}
```

#### Update User
```http
PUT /api/admin/users/{user_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "email": "newemail@example.com",
  "role": "admin"
}
```

#### Delete User
```http
DELETE /api/admin/users/{user_id}
Authorization: Bearer <token>
```

### API Tokens

#### Create Token
```http
POST /api/tokens
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "My Chrome Extension"
}
```

**Response:**
```json
{
  "token": "vdtn_abc123def456...",
  "name": "My Chrome Extension",
  "created_at": "2024-01-01T12:00:00Z"
}
```

#### List Tokens
```http
GET /api/tokens
Authorization: Bearer <token>
```

#### Delete Token
```http
DELETE /api/tokens/{token_id}
Authorization: Bearer <token>
```

### WebSocket

#### Connection
```javascript
const ws = new WebSocket(
  `ws://your-nas-ip:8000/ws?token=${jwt_token}`
);

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Progress:', data);
};
```

#### Message Format
```json
{
  "type": "download_progress",
  "download_id": "abc123",
  "progress": 45.5,
  "speed": "5.2 MB/s",
  "eta": "2m 30s",
  "status": "downloading"
}
```

### Error Response

#### Format
```json
{
  "detail": "Error message",
  "status_code": 400
}
```

#### Status Codes
- `200`: Success
- `201`: Created
- `400`: Bad Request
- `401`: Unauthorized
- `403`: Forbidden
- `404`: Not Found
- `429`: Too Many Requests
- `500`: Internal Server Error


---

## Security & Privacy

### Security Features

#### Authentication Security
- JWT tokens (30-day expiration)
- bcrypt password hashing
- Rate limiting
- CSRF protection
- Session management

#### Data Security
- SSO Client Secret encryption
- Telegram bot token encryption
- API token hashing
- HTTPS support (production)

#### Access Control
- Role-based permissions
- Granular permission system
- IP-based restrictions (optional)
- File ownership verification

### Privacy Policy

#### Information Collected
- Username
- Email (optional)
- Password (hashed)
- Download history
- Access logs

#### Information Usage
- Authentication and authorization
- Service provision
- Statistics and analysis
- Troubleshooting

#### Information Retention
- User accounts: Until deletion
- Download history: Until file deletion
- Logs: 30 days (configurable)

#### Information Deletion
- All data deleted on account deletion
- Related records deleted on file deletion
- Automatic log deletion (30 days)

### Security Recommendations

#### For Admins
- Use strong JWT_SECRET
- Regular password changes
- Principle of least privilege
- Regular log reviews
- Encrypted backups

#### For Users
- Use strong passwords
- Enable 2FA (planned)
- Keep API tokens safe
- Report suspicious activity
- Regular token rotation

---

## License & Legal Notice

### License

This project is distributed under the MIT License.

### Legal Notice

**This software is a TOOL for personal media archiving and backup purposes.**

#### User Responsibility
- You choose what content to download
- You are responsible for complying with copyright laws
- You must respect platform Terms of Service
- The developer is not responsible for how you use this tool

#### Legitimate Use
✅ Backing up your own uploaded content  
✅ Creative Commons licensed content  
✅ Public domain materials  
✅ Educational Fair Use  
✅ Personal backup of legally purchased content  

#### Prohibited Use
❌ Downloading copyrighted content without permission  
❌ Commercial redistribution of downloaded content  
❌ Violating platform Terms of Service  
❌ Mass downloading for commercial purposes  

---

## Contributing & Support

### Contributing

This is a personal project maintained for personal use. Pull requests are not actively reviewed.

To add features or fix bugs:
- Fork the repository and make changes
- Maintain your own fork
- Share your fork if others might benefit

### Bug Reports

Bug reports via GitHub Issues are welcome.

### Support

- GitHub Issues: Bug reports and feature requests
- Documentation: This wiki and README
- Community: GitHub Discussions (if enabled)

---

## Credits

### Open Source Used

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - Video download engine
- [FastAPI](https://fastapi.tiangolo.com/) - Python web framework
- [React](https://react.dev/) - UI library
- [TailwindCSS](https://tailwindcss.com/) - CSS framework
- [Lucide Icons](https://lucide.dev/) - Icon library
- [python-telegram-bot](https://python-telegram-bot.org/) - Telegram bot library

### Developer

This project is developed and maintained as a personal project.

---

## Changelog

### v1.2.0 (2026-12-06)

- **3-Tier Playlist & YouTube Auto-Mix Controls**: Separate Super Admin system toggles, max-item limits (Super Admin unlimited), rate-limit behavior (`stop` default / `wait`), role & per-user permissions (`can_download_playlist`, `can_download_mix`, default OFF except Super Admin), and user Save Settings toggles (default OFF).
- **Item-by-Item Immediate Finalization & Quota/Rate-Limit Enforcement**: Playlists decompose into per-item downloads that move immediately out of `.vdtn-tmp` into the final folder and DB, enforce `storage_quota_gb` and per-item rate limits, and yield the execution lock between items.
- **Download Cancellation, Queue WebSocket Sync, Startup `.vdtn-tmp` Cleanup & Log Optimization**: Added `POST /api/download/{id}/cancel` with queue Cancel button, fixed WebSocket connection replacement & active-download re-sync on reload/tab switch, added HLS fragment progress fallback, startup orphan `.vdtn-tmp` cleanup, ~97% progress log reduction, and Telegram `RetryAfter` flood backoff.

### v1.1.14 (2026-12-02)

- **Full Frontend Security Patch (`npm audit`: 0 vulnerabilities)**: Upgraded `vite` to `^6.4.6` (`6.4.6`), `@vitejs/plugin-react` to `^4.7.0`, `i18next` to `^26.7.2`, and `react-i18next` to `^17.1.13`, removed unused `react-router-dom`, patched transitive dependencies (`follow-redirects@1.16.3`, `postcss-selector-parser@6.1.6`, `source-map-js@1.3.0`), and committed `package-lock.json` (keeping `node:18-alpine` compatibility).
- **Dev Server Binding Hardening**: Changed `server.host` in `vite.config.js` from `'0.0.0.0'` to `'127.0.0.1'` so local development sessions do not bind to external interfaces by default.

### v1.1.13-1 (2026-11-22)

- **Mobile List View Layout Fix**: Fixed horizontal overflow in mobile List View caused by missing `w-full min-w-0` on `<main>`, which clipped the search/filter bar and pushed row action buttons off-screen.
- **Mobile Responsive Polish**: Added clean filename truncation, a dedicated mobile metadata line, left-aligned mobile action buttons (`justify-start lg:justify-end`), and safe wrapping across filter bars, Public Board, and Folder View.

### v1.1.13 (2026-11-22)

- **Integrated Video Memo / Description**: Added an editable **Memo / Description** section inside the Video Info modal with XSS-safe clickable URLs, collapsible long-text view, one-click copy, and full library search across filenames and memos.
- **Save Settings Tab & Optional Description Auto-Save**: Expanded Account Settings → **Save Settings** with an optional **Auto-save video description on download** toggle (default OFF) that stores standard `yt-dlp` description metadata across Web UI, browser extension, and Telegram bot downloads without overwriting manually edited memos.
- **Subtle Info Icon Indicator**: Highlighted the `i` info button in cyan on grid cards and list rows when a file has a saved memo or description.

### v1.1.12 (2026-11-21)

- **Fullscreen Aspect-Ratio Fix**: Fixed 4-sided letterboxing on lower-resolution or non-16:9 videos (e.g., 592p, 21:9, 10:9) so `<video>` scales cleanly to fill the screen (`w-full h-full object-contain`).
- **Player Subtitle Playback**: Added on-the-fly SRT→WebVTT subtitle streaming (`/api/file/{file_id}/subtitle` and `/api/public-board/files/{file_id}/subtitle`), CC language track selector, `C` shortcut toggle, and a customizable caption overlay (font size, font family, text color, background opacity, and vertical position).
- **Dedicated Subtitles Settings Tab**: Added a **Subtitles** tab in Account Settings to configure server-wide automatic subtitle co-downloading (multi-language selection, SRT/VTT format, auto-generated captions) across Web UI, browser extension, and Telegram bot, alongside browser player display preferences.
- **Clean Library Subtitle Display**: Fixed subtitle file size and thumbnail metadata, hid standalone subtitles from `All Types` (shown cleanly in the `Subtitle` tab with dedicated `SRT · KO` cards), and added `CC` badges to videos with matching subtitles.

### v1.1.11 (2026-11-21)

- **Multi-View Library & Public Board**: Added Grid, List (with sortable column headers), and Folder views (actual NAS paths plus grouping by Month, Site, or Uploader) with full file action parity across every view.
- **Browse Mode Switcher**: Added selectable Infinite Scroll and Pagination (`12 / 24 / 48 / 96` items per page) modes saved in `localStorage`.
- **Repeat & Shuffle Playback**: Added Repeat All, Repeat One, and Shuffle playback controls to the media player, plus playlist continuity on Public Board.
- **Support Links**: Added Buy Me a Coffee support links to the footer and Account Settings modal.

### v1.1.10 (2026-11-01)

- **Download Filename Preservation**: Fixed distorted filenames when downloads were initiated via browser extension or API with URLs or video IDs as the filename parameter, ensuring the actual video title extracted by yt-dlp is preserved.

### v1.1.9 (2026-09-21)

- **Library Duration Recovery**: Normalizes fractional media durations before saving new downloads and repairs existing fractional duration records at backend startup.
- **Library Loading Reliability**: A malformed duration in one file can no longer prevent the entire owner's library from loading. No file re-download or library synchronization is required.

### v1.1.8-2 (2026-09-12)

- **Administrator Recovery Login**: When local login is disabled, only super administrators connecting directly to an internal IP over HTTP can use recovery login.
- **Reverse-Proxy Access**: Hides the administrator login button and blocks username/password authentication through `/api/login` and `/rest`, while retaining SSO and API token authentication.
- **Login Screen and Proxy Handling**: Preserves upstream proxy information in the bundled Nginx and keeps password forms hidden until settings are verified.

### v1.1.8-1 (2026-09-03)
- **Shared-Link Unicode Filenames**: Anonymous, download-enabled share links now deliver filenames containing Korean, Unicode, spaces, or special characters with an RFC-compliant `Content-Disposition` header

### v1.1.8 (2026-08-30)
- **Role-Based Request Limits**: Applied role-based download request limits to `/rest` and `/api/download`, with user-specific limits taking precedence over role defaults
- **Sequential Server Execution**: Processes download requests sequentially to stabilize execution order and resource usage
- **Rate-Limit Response Headers**: Provides response headers so clients can determine the wait time after an HTTP 429 rate-limit response and retry
- **Origin Server 429 Automatic Retry**: When an origin server returns HTTP 429, the server waits 30 or 60 seconds before retrying automatically
- **Per-Request File Isolation and Result Preservation**: Separates working files by request and preserves every result file produced by a single request

### v1.1.7 (2026-01-05)
- **Video Metadata Display**: Added video metadata viewing in library
  - Resolution badge display (top-right of thumbnail)
  - Detailed metadata modal (resolution, codec, bitrate, framerate)
  - Automatic metadata extraction during download
  - Batch metadata extraction for existing files (Super Admin)
  - Improved resolution display for vertical videos

### v1.1.6 (2024-12-04)
- **File Rename**: Added file rename functionality in library
  - Security validation (path traversal prevention, invalid character filtering)
  - Automatic file extension preservation
  - Duplicate filename detection
  - Real-time input validation
  - Full Korean/English support
- **Download Folder Organization**: Added user-configurable folder organization
  - Root, date-based, site-based, and combined modes
  - Two-step selection UI
  - Telegram bot integration
- **Bug Fixes**: Improved thumbnail deletion logic (support for all image formats)

### v1.1.5 (2025-11-24)
- Wiki documentation added (Korean/English)
- Documentation and version info corrections

### v1.1.4 (2025-11-20)
- Update notification system
- Automated version management system
- Timestamp-based update detection

### v1.1.3 (2025-11-19)
- User approval system
- Admin approval mode
- Improved inactive user handling

### v1.1.2 (2025-11-18)
- Telegram bot integration
- Automatic whitelist feature
- Bot Chat ID reset functionality

### v1.1.1 (2025-11-18)
- Browser extension support fixes
- API compatibility improvements

### v1.1.0 (2025-11-17)
- SSO authentication (Google, Microsoft, GitHub, Synology, Authentik, Generic OIDC)
- API token authentication
- Display name feature (30-day cooldown)
- Local login enable/disable option
- SSO settings UI improvements
- Complete multi-language support (Korean, English)

### v1.0.0 (2025-11-15)
- Initial release
- Basic download functionality (yt-dlp based)
- User authentication and permission management
- File library (search, filtering, pagination)
- File sharing and public board
- WebSocket real-time progress
- Docker deployment
- Dark theme UI

---

## FAQ

### Q: What sites are supported?
A: Supports 1000+ sites that yt-dlp supports, including YouTube, Vimeo, Twitch, Facebook, Instagram, Twitter/X, TikTok, and more.

### Q: Download speed is slow.
A: Network speed, server resources, and concurrent downloads affect speed. Try reducing concurrent downloads or check server resources.

### Q: SSO login doesn't work.
A: Check Client ID/Secret and Redirect URI settings. See [SSO Authentication](#sso-authentication) section for details.

### Q: Telegram bot not responding.
A: Check bot status and send `/start` command. See [Telegram Bot Integration](#telegram-bot-integration) section for details.

### Q: Can't delete files.
A: Check permissions. You can only delete your own files. Admins can delete all files.

### Q: How to update?
A: See [Update Notifications](#update-notifications) section. Easy to update with Docker Compose.

### Q: How to backup?
A: Backup `data/` folder (database) and `downloads/` folder (files). See [Settings & Configuration](#settings--configuration) section for details.

### Q: Can I use commercially?
A: This project is for personal use. Commercial use is not recommended and must comply with copyright laws.

---

**Last Updated:** 2026-12-06
**Version:** 1.2.0
**Documentation Version:** 1.1
