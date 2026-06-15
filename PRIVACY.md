# LoopPost Privacy Policy

**Last updated:** June 16, 2026

LoopPost (“the App”) is a macOS desktop application that helps you compose short videos from your own files and publish them to social platforms you connect (for example YouTube and TikTok).

This policy describes what data the App processes, where it is stored, and your choices.

## Summary

- LoopPost runs on your Mac. Your source videos stay on your machine unless you choose to publish them.
- The App does not operate a LoopPost-owned cloud backend that stores your videos or personal content.
- Platform login uses official OAuth flows; access tokens are stored locally in the macOS Keychain on your device.
- You can disconnect platforms and delete local data at any time.

## Information we process

### Data you provide

- **Video files and folders** you select for concept pools and output directories.
- **App settings** (production preferences, metadata templates, schedule times, platform toggles).
- **Optional text overlays** and publish metadata (titles, descriptions, hashtags) you configure or that the App generates from your scripts.

### Data from connected platforms

When you choose to connect a platform, LoopPost uses that platform’s APIs only for the features you enable:

| Platform | Typical data | Purpose |
|----------|--------------|---------|
| YouTube | OAuth tokens, channel identifier | Upload Shorts you produced |
| TikTok | OAuth tokens, basic profile identifier | Upload videos you produced |
| Instagram (if enabled) | OAuth tokens | Reels upload when configured |

LoopPost requests only the scopes required for login and publishing (for example `video.publish` on TikTok). It does not sell your data or use it for advertising.

### Data we do not collect

- No LoopPost account or central user database.
- No analytics SDK that tracks you across apps or websites.
- No upload of your raw video library to LoopPost servers (there are no such servers for content storage).

## How data is stored

- **Videos and exports:** On disk in folders you choose.
- **Settings:** Local Core Data database in the App’s container on your Mac.
- **OAuth tokens:** macOS Keychain, scoped per platform (`app.looppost.auth.*`).
- **Developer API credentials** (`CLIENT_KEY` / `CLIENT_SECRET` for TikTok, etc.) are configured by you in local plist files bundled with your build; they are not transmitted to LoopPost.

## OAuth and third-party services

Authorization uses each provider’s official endpoints (for example TikTok Login Kit with PKCE and a local loopback redirect on `127.0.0.1` for desktop login). When you publish, video files and metadata are sent directly from your Mac to the platform you selected.

Third-party policies also apply:

- [TikTok Developer Terms](https://developers.tiktok.com/doc/our-guidelines-developer-guidelines/)
- [Google / YouTube API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy)
- [Meta Platform Terms](https://developers.facebook.com/terms/) (if Instagram is used)

## Your choices

- **Connect / disconnect** platforms in the App sidebar (YouTube, TikTok, etc.).
- **Disable auto-publish** or deselect platforms before production.
- **Remove** the App and delete its data from your Mac.
- **Revoke** access in each platform’s account or developer settings.

## Children

LoopPost is not directed at children under 13. We do not knowingly collect personal information from children.

## Changes

We may update this policy as the App evolves. The “Last updated” date at the top will change when we do. Continued use after changes means you accept the updated policy.

## Contact

For privacy questions about LoopPost, open an issue on the project repository or contact the maintainer via GitHub.

---

*TikTok Developer Portal: use this document as the Privacy Policy URL for the LoopPost macOS application.*
