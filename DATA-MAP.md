# Data Map — what the app actually does

Source of truth for the privacy policy. If the app changes, update this first, then
mirror into `index.html` + `uk.html`. Keep it accurate — store reviewers cross-check.

_Last synced with app: 23 June 2026_

## Identity / accounts
- No login, no account, no email/name required to play.

## Stored ONLY on device (AsyncStorage, never transmitted)
- Player names, custom questions, blacklist
- Language, theme, sound, swipe hints, clothing mode, age rating
- `isPremium`, onboarding flag, games-played counter, push-asked flag

## Stored in our backend (Google Firebase Firestore)
| Collection | Data | Personal? |
|---|---|---|
| `questions` / `types` / `props` | Game content | No |
| `pushTokens` | `{ token, platform, language, updatedAt }` | Device identifier |

## Third-party SDKs and what they touch
| SDK / service | Package | Data |
|---|---|---|
| Google AdMob | `react-native-google-mobile-ads` | Advertising ID (IDFA/AAID), IP, device info, ad interactions |
| Firebase Firestore | `firebase` | Content + push token storage |
| Expo Notifications | `expo-notifications` | Push token (device id) |
| RevenueCat | `react-native-purchases` | Anonymous app user id, purchase/receipt info |
| Apple / Google billing | (store) | Payment (we never see card data) |

## Ads detail
- Banner (bottom) + Rewarded (opt-in: watch ad → unlock a 21+ premium question).
- Currently requests non-personalized ads by default; may become personalized with consent.
- Interstitial units exist but are NOT wired into the app right now.

## Notifications
- Permission requested after the first game (not on first launch).
- Used for: app updates, new app announcements, discount offers.

## Analytics
- None. Google Analytics is NOT enabled on the Firebase project.

## Age
- 18+ adult party game. Not directed to children.

## NOT collected
- No contacts, photos, precise GPS location, microphone recordings sent to us, health data.
- (App has RECORD_AUDIO / MODIFY_AUDIO_SETTINGS Android permissions for sound playback only;
  no audio is recorded or transmitted.)
