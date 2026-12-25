# App Store pre-submission self-check (agent-verifiable)

Every item is written so a coding agent can confirm it from the repository, the build, or a live URL.
Record `PASS` / `FAIL` / `N/A` with evidence (file:line, command output, or URL + HTTP status). Never mark PASS without evidence.

Grounding: Apple App Store Review Guidelines (https://developer.apple.com/app-store/review/guidelines/), App Privacy Details, App Review Help 5.1.1(v) account deletion, App Store Connect screenshot specifications - fetched 2026-12-25.

## 1. Metadata & App Review readiness (Guidelines 2.1 / 2.3)

- [ ] 1.1 App name / subtitle / description match what the app actually does; no claims for unreleased features.
- [ ] 1.2 Screenshots show the app in use (2.3.3) and current UI; required sizes, e.g. iPhone 6.9: 1320x2868 / 1290x2796 / 1260x2736; iPad 13-inch if iPad is supported.
- [ ] 1.3 No placeholder text, empty pages, `coming soon` or lorem ipsum in the app.
- [ ] 1.4 Support URL, marketing URL and privacy policy URL are live (HTTP 200, real content).
- [ ] 1.5 App Review notes include: active demo account credentials, steps for non-obvious features, explanation of in-app purchases.
- [ ] 1.6 Backend is live and reachable during review; demo account login works.
- [ ] 1.7 Age rating questionnaire completed in App Store Connect (Kids Category only if designed for kids).
- [ ] 1.8 Export compliance answered (`ITSAppUsesNonExemptEncryption` in Info.plist).

## 2. Login & account (Guidelines 4.8 / 5.1.1(v))

- [ ] 2.1 If the app offers any third-party / social login (Google, Facebook, X, WeChat, LinkedIn ...), it must also offer Sign in with Apple (or another login service meeting 4.8: name+email only, hide-my-email, no ad tracking without consent).
- [ ] 2.2 Sign in with Apple capability enabled and backend token validation works.
- [ ] 2.3 If account creation exists, in-app account deletion exists (5.1.1(v)), easy to find in account settings, with a straightforward confirmation; deletes the whole account record + associated personal data (deactivate-only is not enough).
- [ ] 2.4 Deletion flow handles confirmation, final state and error paths.

## 3. Privacy (Guidelines 5.1.1 / 5.1.2)

- [ ] 3.1 Every permission used has a purpose string in Info.plist (NSCameraUsageDescription, NSPhotoLibraryUsageDescription, NSLocationWhenInUseUsageDescription, NSContactsUsageDescription, NSMicrophoneUsageDescription ...): specific and clear (5.1.1(ii)).
- [ ] 3.2 No permission request without a user action that needs it.
- [ ] 3.3 App Privacy answers in App Store Connect match what the app + SDKs collect (Clerk, Convex, Sentry, analytics).
- [ ] 3.4 Privacy manifest present: `PrivacyInfo.xcprivacy` + required-reason API declarations; third-party SDK manifests.
- [ ] 3.5 If tracking across apps/websites: App Tracking Transparency prompt (`NSUserTrackingUsageDescription`) before any tracking (5.1.2).
- [ ] 3.6 In-app privacy policy link in settings.
- [ ] 3.7 Data minimization: only collect what the app needs.

## 4. Payments (Guidelines 3.1.1 / 3.1.2)

- [ ] 4.1 Unlocking digital content/features/subscriptions uses In-App Purchase only (StoreKit / expo-iap / RevenueCat). No license keys, QR codes, or external payment links for digital goods.
- [ ] 4.2 Restore purchases available.
- [ ] 4.3 Auto-renewable subscriptions: title, length, price and links to Terms of Use + Privacy Policy shown before purchase (3.1.2).
- [ ] 4.4 Physical goods/services may use other payment methods (3.1.3).

## 5. User-generated content & AI (Guideline 1.2)

If users can create, upload, share or generate content (incl. AI content) - otherwise N/A:

- [ ] 5.1 Filtering for objectionable material
- [ ] 5.2 Report-content mechanism
- [ ] 5.3 Block abusive users
- [ ] 5.4 Published developer contact info
- [ ] 5.5 Moderation for AI chat / generated content

## 6. Technical (Guidelines 2.5 / 2.1)

- [ ] 6.1 Built with the current Xcode / iOS SDK required by App Store Connect.
- [ ] 6.2 Tested on a real device via a development or TestFlight build (not only simulator).
- [ ] 6.3 IPv6-only compatible (2.5.5): no hard-coded IPv4-only URLs.
- [ ] 6.4 No private API, no dynamic executable-code download (2.5.2).
- [ ] 6.5 App Transport Security: all URLs HTTPS.
- [ ] 6.6 App launches and runs without crash; backend up.

## 7. After submission

- [ ] 7.1 TestFlight test
- [ ] 7.2 Sentry / error monitoring + alert test
- [ ] 7.3 Crash-free launch check

## Quick agent commands

```
# purpose strings
grep -rn "UsageDescription" ios/ app.json app.config.* 2>/dev/null
# Sign in with Apple
grep -rn -e ASAuthorizationAppleIDProvider -e SignInWithAppleButton -e apple-authentication .
# third-party logins
grep -rni -e "GoogleSignIn" -e "FBSDK" -e "wechat" -e "oauth" .
# account deletion
grep -rni -e "delete account" -e "deleteAccount" -e "删除账号" .
# in-app purchase
grep -rn -e "StoreKit" -e "expo-iap" -e "RevenueCat" -e "restore purchases" .
# placeholder text
grep -rni -e "lorem" -e "coming soon" -e "TBD" -e "placeholder" src
# privacy manifest
find . -name "PrivacyInfo.xcprivacy"
# URL liveness (expect 200)
curl -s -o /dev/null -w "%{http_code} %{url_effective}\n" <privacy-url> <support-url> <marketing-url>
```

## Apple sources (fetched 2026-12-25)

- App Store Review Guidelines: https://developer.apple.com/app-store/review/guidelines/
- App Privacy Details: https://developer.apple.com/app-store/app-privacy-details/
- 5.1.1(v) account deletion: https://developer.apple.com/support/offering-account-deletion-in-your-app/
- Screenshot specifications: https://developer.apple.com/help/app-store-connect/reference/screenshot-specifications/
- Sign in with Apple: https://developer.apple.com/sign-in-with-apple/
- Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines/
- App Store Connect Help: https://developer.apple.com/help/app-store-connect/
