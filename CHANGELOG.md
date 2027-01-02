# Changelog

All notable changes to the EVAPPS4U privacy policy site
(https://privacy.edgestoneventures.com/) are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
A MINOR version is a change to what the policy says. A PATCH is a fix to the
site that leaves the policy text unchanged.

## [Unreleased]

### Added

- iPhone, in all 12 languages: the Apple App Store under Third-Party Services,
  In-App Purchases (bought under the Apple Account, restored on another device,
  refunds handled by Apple) and the Summary. Children's Privacy now names both
  stores, and says a parent can approve on iPhone through Ask to Buy. Last
  Updated is now January 1, 2027.
- "Children's Privacy" section, in all 12 languages, for apps made for
  children as well as adults (such as Math Practice and Sumtrek), which treat
  every user as a child: no ads, or only AdMob ads set up for children (rated
  for general audiences, not personalized, no advertising ID, AdMob's own ID
  off); no analytics; no personal information asked for; progress kept on the
  device; voice processed on the device; purchases only through Google Play.
  Includes the under-13 statement and how to ask for deletion.
- A microphone paragraph under Permissions: voice input is turned into text on
  the device, and no audio is recorded, kept or sent. A matching Summary
  bullet. Last Updated is now December 31, 2026.
- Two sentences under Permissions, in all 12 languages: apps that download
  content (such as published lottery results) send no personal information,
  and a photo taken to read something (such as a paper ticket) is processed
  on the device, deleted after reading and never uploaded. Last Updated is
  now December 26, 2026.
- `app-ads.txt` at the site root, listing the EVAPPS4U AdMob publisher ID
  (`pub-8425339312008711`), so AdMob can verify our apps. This domain is the
  developer website on the Google Play listings.
- Google Play Billing and Google User Messaging Platform under Third-Party
  Services, in all 12 languages.
- "Your Consent Choices" and "In-App Purchases" sections, and two matching
  Summary bullets, in all 12 languages.

### Changed

- Children's Privacy, in all 12 languages: "no analytics services" now reads
  no analytics service "of our own", and says that where an app shows ads or
  sells in-app purchases, Google's ad and purchase services receive limited
  device, ad and purchase information to provide, measure and secure them,
  under Google's Privacy Policy. (The Play Billing Library carries Google's
  own logging, so even an app with no ads sends Google some data.)
- AdMob is described as used by "some of our Apps" rather than all of them,
  in the intro, the Permissions internet note and the Summary.
- "Last Updated" is now November 24, 2026 on every page.

### Fixed

- The iOS step under Ad Personalization, in all 12 languages, now points to
  Privacy & Security > Tracking. The old step (Apple Advertising) only changes
  Apple's own ads, not AdMob's.
- Language links pointed at `/privacy-policy/<lang>/`, which 404s on the
  custom domain. They now point at `/<lang>/`.

## [1.0.0] - 2026-02-20

### Added

- EVAPPS4U privacy policy in 12 languages, served from the custom domain
  privacy.edgestoneventures.com.

[Unreleased]: https://github.com/EVAPPS4U/privacy-policy/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/EVAPPS4U/privacy-policy/releases/tag/v1.0.0
