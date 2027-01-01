# Changelog

Currently no announcements for this mod.

## 1.7.2

- Hopefully fixed something

## 1.7.1

- Updated to Geode 6.0.0-beta.3
- Updated to Node IDs 1.24.0-beta.1
- Updated to Editor Level ID API 2.1.0

## 1.7.0

- Added rating tiers to difficulty face
- Moved difficulty face to webhook footer icon
- Remove legacy level upload custom message `{lengh}` typo
- Internal improvements

## 1.6.1

- Added difficulty face emojis

## 1.6.0

- More compact message format
- Optimized the code

## 1.5.3

- Fixed being stuck on loading when returning to editor after completing a level

## 1.5.2

- Fixed delayed screenshot webhooks crashing on iOS

## 1.5.1

- New screenshot resizer
- Internal improvements

## 1.5.0

- Rewrote the whole mod

## 1.4.4

- Configurable screenshot delay

## 1.4.3

- Fixed switching startpos to 0 triggers new best message
- New logo

## 1.4.2

- Seperate toggle for **Practice Run Complete!**

## 1.4.1

- Custom embed accent colors
- New logo

## 1.4.0

- New cheat detection system based on [Death Tracker](https://github.com/abb2k/death-tracker/)

## 1.3.1

- Removed **Ignore Noclip Runs** (it's broken on 1.3.0)

## 1.3.0

- Level upload/update notifications (by [MalikHw47](https://youtube.com/@MalikHw47))
- Per-slot custom text for upload/update notifications

## 1.2.2

- **New Best** minimum percentage

## 1.2.1

- Made the webhook display name optional

## 1.2.0

- Configurable screenshots
- Fixed some UI issues

## 1.1.3

- 4 extra webhook urls per profile

## 1.1.2

- Actually close the Geode settings page after loading a profile

## 1.1.1

- Profile manager uses button setting (with **Manage Profiles**) and other UI/UX + internal improvements
- Loading a profile closes Geode settings without the extra unsaved-changes discard prompt

## 1.1.0

- Profile manager

## 1.0.7

- Startpos level complete message
- Fixed **New Best** webhook during startpos bug

## 1.0.6

- Button to add/remove level ID on info page
- Local level ID support
- Don't send redacted messages
- Level ID filter applies to editor open/exit too
- Startpos progress

## 1.0.5

- Use Geode utils for splitting level ID list

## 1.0.4

- Level ID filter with All/Blacklist/Whitelist modes

## 1.0.3

- Send death message after a minimum percentage

## 1.0.2

- Reworked the codebase
- Optional blocking mode only for **Closed Geometry Dash**, all other webhooks use async
- Webhook stuff, HTTPS check, URL trim, optional `Retry-After` on 429, retry wait off game callback thread
- Removed buggy and useless idle tracker
- Removed "after {time}" text because it's already in the footer

## 1.0.1

- Option for using thread blocking requests
- Major code clean up

## 1.0.0

- Initial release
