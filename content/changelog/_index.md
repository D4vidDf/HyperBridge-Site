---
title: "Changelog"
description: "Release history and updates for HyperBridge (English)."
showTableOfContents: true
---

Follow the latest updates, features, and release history for **HyperBridge**.

---

## HyperBridge v0.6.1 🚀

This maintenance and feature update introduces **System Toggles Island**, **Lock Screen support for the native Permanent Island**, **Simplified Chinese (`zh-rCN`) localization**, **`{action.N.title}` tokens** for Widget Studio, and key lifecycle and Shizuku reliability fixes.

---

### 🌟 What's New & Highlights

* **🎛️ System Toggles Island ([#493](https://github.com/D4vidDf/HyperBridge/pull/493))**: New "System toggles" integration (off by default) that displays a brief (~3 s) island when flipping battery saver, airplane mode, Do Not Disturb, silent/vibrate/ring, Bluetooth, Wi-Fi, mobile data, hotspot, NFC, location, or auto-brightness. Tapping the island opens the corresponding Settings page, with individual per-toggle switches in settings.
* **🔒 Native Permanent Island on Lock Screen ([#517](https://github.com/D4vidDf/HyperBridge/pull/517))**: Added a **Show on Lock Screen** switch in Permanent Island settings (off by default) so HyperOS's native Permanent Island pill stays visible at the camera cutout while the device is locked, without requiring an accessibility overlay.
* **🧩 `{action.N.title}` Token in Widget Studio ([#512](https://github.com/D4vidDf/HyperBridge/pull/512))**: Studio formulas can now read notification action button labels by index (`{action.0.title}`, `{action.1.title}`), enabling micro-widgets to react to toggle-style notification actions.
* **🇨🇳 Simplified Chinese (`zh-rCN`) Localization ([#503](https://github.com/D4vidDf/HyperBridge/pull/503))**: Added full Simplified Chinese (`values-zh-rCN`) translation support.

---

### 🐛 Bug Fixes & Reliability

* **Bring Back Swiped Permanent Island ([#518](https://github.com/D4vidDf/HyperBridge/pull/518))**: Fixed an issue where swiping the Permanent Island pill left dismissed it until the screen was turned off and back on (or the device was unlocked).
* **Shizuku Workaround Update Routing ([#511](https://github.com/D4vidDf/HyperBridge/pull/511))**: Stateful island controllers now route update posts through `ShizukuManager.notifyInPlace()` on CN ROMs with the Shizuku/XMSF workaround enabled, rather than only the initial post.
* **Lifecycle & Original Notification Removal ([#521](https://github.com/D4vidDf/HyperBridge/pull/521))**: Fixed "Remove original notification" for messaging sources by canceling with the real `sbn.key`, and properly retired stale and orphaned islands.

---

### What's Changed

* feat(system): system toggles island for battery saver, DND, Bluetooth and more (#403) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/493
* Add Simplified Chinese (zh-rCN) localization by @lifefuck in https://github.com/D4vidDf/HyperBridge/pull/503
* fix: route island update posts through the Shizuku workaround path by @xihale in https://github.com/D4vidDf/HyperBridge/pull/511
* feat(widget): expose notification action titles as {action.N.title} by @GabrielVictorF in https://github.com/D4vidDf/HyperBridge/pull/512
* feat(permanent-island): show native permanent island on the lock screen by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/517
* Fix/bring back swiped permanent island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/518
* fix(lifecycle): remove originals by real key, retire stale and orphaned islands by @bnsware in https://github.com/D4vidDf/HyperBridge/pull/521

### New Contributors

* @lifefuck made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/503
* @xihale made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/511
* @GabrielVictorF made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/512
* @bnsware made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/521

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0_6_0...v0.6.1

---

## HyperBridge v0.6.0 🚀 — The Spatial & Customization Update

Welcome to the official, stable release of **HyperBridge v0.6.0**! 🎉

**v0.6.0** is our largest and most transformative release to date. Over multiple development and beta iterations, HyperBridge has evolved from a notification bridge into a full-fledged **spatial micro-widget studio**, an open **custom translator engine**, and an **adaptive large-screen companion** for Xiaomi HyperOS.

Whether you want to build custom KWGT-style Dynamic Island widgets, localize and customize any app’s notifications with regex, or monitor real-time charging, privacy indicators (camera/microphone), screen recordings, and VPN sessions, 0.6.0 gives you total control.

---

### 🌟 Headline Highlights

#### 🎨 1. Studio Design & Spatial Micro-Widgets (KWGT-Style)
Build, customize, and bind interactive micro-widgets that render directly into your HyperOS Super Island as native Android views (`RemoteViews`):
* **Layer-Based Node Tree**: Arrange, group, and style containers (`Row`, `Column`, `Box`) alongside content elements (`Text`, `Button`, `Image`, `Progress`, `Shape`).
* **Spatial Sizing Modes**: Design layouts optimized for all island dimensions: **Small**, **Medium**, **Large**, **Extra-Large**, and **Snapshot**.
* **Dynamic Tokens & Formulas**: Bind live notification payloads (`{notif.title}`, `{notif.text}`), media playback tokens (`{media.remaining}`), device telemetry (`{device.battery}`), variables, and conditional formulas.
* **Conditional Visibility (`showIf`)**: Display elements conditionally (e.g., show progress only during active downloads, or render buttons only when an inline reply is present).
* **Interactive Button Triggers**: Trigger notification actions, smart actions, inline replies, media controls, or custom deep links directly from island buttons, featuring stateful icon overrides (e.g. dynamic play/pause swaps).
* **Typography & Fonts**: Import custom TTF/OTF fonts directly into the studio, rendered to high-resolution bitmaps for crisp display.
* **Styling Freedom**: Transparent root canvas support, per-container theme overrides, and root picture backgrounds.
* **Live Scenario Switcher**: Stress-test your design right inside the editor against simulated audio playback, OTP messages, downloads, and incoming calls.
* **Portable `.hwidget` Packaging**: One-tap export, file association import modals, and full system backup integration.

📖 **Learn More in the Docs:**
* [Widget Studio Overview & Editor Guide](https://hyper-bridge.app/docs/widget-studio/custom-widget-studio/)
* [Widget Elements & Node Properties](https://hyper-bridge.app/docs/widget-studio/custom-widget-elements/)
* [Dynamic Tokens, Formulas & `showIf` Conditions](https://hyper-bridge.app/docs/widget-studio/custom-widget-formulas-conditions/)
* [Custom Widget Color Schemes & Overrides](https://hyper-bridge.app/docs/customization/custom-widget-color-schemes/)
* [`.hwidget` Files, Bundling & Packaging](https://hyper-bridge.app/docs/widget-studio/custom-widget-files-packaging/)

---

#### 🧩 2. Custom Translators Framework (`.htrans`) & RAW_PARAM_V2
Take complete control over how third-party app notifications display on the Super Island:
* **Built-in Visual Translator Editor**: Create and test custom rules without waiting for app updates.
* **Flexible Matching**: Regex pattern extraction, dynamic variable mapping, custom action assignment, and theme bindings.
* **Granular Pill Slot Customization & Contextual Extractions**: Choose custom left-slot graphics/text and categorized right-slot modes—including Smart Auto-Detect, 2FA/OTP codes, Flight & Boarding Pass details, unread chat badges (`+3`), progress percentages, and elapsed vs. remaining media playback counters (scoped strictly to custom translators to preserve the classic built-in pill layout).
* **Configurable Timers & Stopwatches**: Dedicated timer start reference modes (*Automatic*, *First Detected*, or *Notification Timestamp*) and count-up/count-down direction for voice calls, gaming sessions, and ongoing notifications without native chronometers.
* **`RAW_PARAM_V2` Super Island Contracts**: Advanced creators can bypass standard templates and construct native HyperOS JSON contracts with dual island layouts (`smallIslandArea` & `bigIslandArea`), `coverInfo`, `progressInfo`, `chatInfo`, `baseInfo`, and `bgInfo`.
* **Lock Screen Adaptation & Privacy**: Dedicated "Show on lock screen" toggle dynamically switching `islandProperty` (0 while locked, 1 unlocked) for keyguard visibility, while strictly respecting system lock screen privacy settings when source notifications hide sensitive content.
* **Alert & Orientation Control**: "Float only on first alert" toggle to suppress repeated heads-up popups on frequently updating progress notifications, plus **"Less in Landscape" Mode** to skip heads-up popups while rotated in landscape orientation.
* **SAF Import/Export**: Bundle and share standalone `.htrans` and `.htrans.zip` packages across devices.

📖 **Learn More in the Docs:**
* [Custom Translators Guide & Visual Editor](https://hyper-bridge.app/docs/customization/custom-translators/)
* [`.htrans` & `RAW_PARAM_V2` Technical Specification](https://hyper-bridge.app/docs/advanced/translators-specification/)
* [App Settings & Notification Behavior](https://hyper-bridge.app/docs/getting-started/app-settings/)

---

#### 📱 3. Adaptive Redesign for Large Screens, Foldables & DeX
Built on modern Window Size Class paradigms to make optimal use of tablets, foldables, and landscape screens:
* **Adaptive 3-Column Studio Workspace**: Panning canvas with fluid viewport adjustments and dedicated side toolbars.
* **Split-Pane & Cascading Panes in Theme Creator**: Inspect theme configurations on one side while tweaking color tokens and components on the other.
* **Dual-Pane Translator Experience**: Cascading navigation for accelerated string localization and translation testing.

📖 **Learn More in the Docs:**
* [Adaptive UI for Tablets, Foldables & Large Screens](https://hyper-bridge.app/docs/getting-started/adaptive-large-screens/)

---

#### ⚡ 4. Context-Aware Smart Action Buttons
Intelligent inline buttons extracted directly from incoming notifications:
* **One-Tap OTP Copy**: Automatically extracts SMS verification codes and one-time passwords for instant clipboard copying.
* **Open Links & Dial Numbers**: Detects URLs and telephone numbers in messages for one-tap browser launching or dialing.
* **Track Parcels**: Automatically identifies carrier tracking codes for immediate delivery lookups.
* **Turn-by-Turn Directions**: Recognizes shared map links and physical street addresses to launch route navigation immediately.
* **M3 Expressive App Exclusion Picker**: Filter and whitelist/blacklist apps with search controls.

📖 **Learn More in the Docs:**
* [Context-Aware Smart Actions Guide](https://hyper-bridge.app/docs/features/smart-actions/)
* [Contributing Smart Action Languages & Patterns](https://hyper-bridge.app/docs/contributing/smart-actions-languages/)

---

#### 🏝️ 5. New System Islands & Telemetry
Expanded native integration for core device features without requiring root:
* **Privacy Indicators Island**: Live island indicators for active microphone and camera usage, featuring customizable indicator styles (sensor icons vs. minimalist colored dots), optional status text for an ultra-compact pill appearance, and real-time preview.
* **System Charging Island**: Real-time charging status island with customizable layout designs, live previews, dedicated charging speed display mode, dual-cell battery wattage calculation, and vendor-specific charge time estimation for Xiaomi devices.
* **Screen Recording Controls**: Direct IPC connection to Xiaomi Screen Recorder (`com.miui.screenrecorder`) to pause, resume, and stop recordings from the island, complete with post-save preview banners.
* **VPN Connectivity**: System-level network observer tracking live duration, country flags, one-tap disconnection, provider priority sorting, and Cloudflare WARP adapter support.
* **USB & Wireless Debugging**: Automatic status island indicating active ADB debugging sessions.
* **System Updates**: Native Super Island integration for tracking download and installation progress of Xiaomi system updates.

📖 **Learn More in the Docs:**
* [System Apps & Telemetry Islands Guide](https://hyper-bridge.app/docs/features/system-apps/)
* [Dynamic Islands Overview](https://hyper-bridge.app/docs/features/dynamic-islands/)

---

#### 🌟 6. Community Showcase & Theming Ecosystem
* **Community Showcase Platform**: Browse and install community creations at [hyper-bridge.app/showcase/](https://hyper-bridge.app/showcase/), with in-app featured banner links.
* **`.hscheme` Packaging Format**: Standardized color scheme packaging specification with strict validation for dependable sharing.
* **Material 3 Expressive Theme Manager**: Redesigned theme screen with smooth list animations and named file sharing.
* **10 Official HyperOS Templates**: Compose layouts using official Xiaomi island designs (delivery tracking, boarding pass, progress transfer, call card, media capsule, etc.).
* **Bento Grid Design Screen**: Unified navigation for Themes, Island Widgets, Custom Designs, and Smart Translators.

📖 **Learn More in the Docs:**
* [Design Hub Overview](https://hyper-bridge.app/docs/customization/design-hub/)
* [Custom Designs & Official HyperOS Templates](https://hyper-bridge.app/docs/features/custom-designs/)
* [Theme Creator & Color Schemes](https://hyper-bridge.app/docs/customization/theme-creator/)
* [`.hscheme` Theme Packaging Specification](https://hyper-bridge.app/docs/advanced/theme-packaging-spec/)
* [Community Showcase Guide](https://hyper-bridge.app/docs/customization/community-showcase/) & [How to Submit Creations](https://hyper-bridge.app/docs/contributing/showcase-submission/)

---

#### ⚡ 7. Performance & Notification Engine 2.0
* **Zero-Latency In-Memory Dispatch**: Preference reads on the notification hot path moved to cached StateFlows, eliminating SQLite/DataStore I/O bottlenecks.
* **Generation Gating & Expiry Registry**: `SourceProcessingGeneration` and `ExpiredIslandRegistry` eliminate notification race conditions, ghost islands, and flickering.
* **Messaging, Shade & Unlock Reliability**: Presentation family tracking resolves group chat bursts ("chat storms") across WhatsApp, Telegram, and Signal, while fixing shade duplication, missing dismiss/reply behaviors, unlock flicker with multiple pending messages, and fallback notification duplication when an island cannot be drawn.
* **AndroidX `MessagingStyle` Avatars**: Profile pictures render cleanly without being incorrectly tinted by system theme colors.
* **Monospaced Media Counters & Seek Sync**: Integrated Xiaomi HyperOS native `sameWidthDigitInfo` on Big Island to prevent visual jitter and island resizing during track playback, alongside accurate seek/scrub counter synchronization.
* **Call & Navigation Lifetimes**: Classifies Incoming, Ongoing, Held, and Ending call states with whole-word mute/unmute keyword matching, cleanly tears down call islands when rewritten into ended/missed follow-ups, and extends call and navigation island lifetimes beyond HyperOS's 1-hour default limit.
* **Permanent Island & Progress Accuracy**: Yields momentarily to native focus notifications before gracefully restoring, remains visible while media is actively playing, and prevents discount percentages or ongoing browser notifications from falsely triggering download progress bars.
* **HyperOS 4 Beta Compatibility**: Guarantees island visibility by ensuring `dismissible: false` parameters are explicitly applied.
* **Direct App Launching**: Messaging capsules launch target apps via direct activity intents, eliminating trampoline delays.

📖 **Learn More in the Docs:**
* [Permanent Island Configuration](https://hyper-bridge.app/docs/features/permanent-island/)
* [Inline Reply & Messaging Islands](https://hyper-bridge.app/docs/features/inline-reply/)
* [Diagnostics & Notification Event Tracking](https://hyper-bridge.app/docs/troubleshooting/diagnostics/)
* [Full HyperBridge Documentation Portal](https://hyper-bridge.app/docs/)

---

### 📋 What's Changed Across the 0.6.0 Milestone

* l10n: Update Korean translation by @alexkoala in [#276](https://github.com/D4vidDf/HyperBridge/pull/276)
* feat(i18n): add comprehensive Arabic language translation by @solom185 in [#280](https://github.com/D4vidDf/HyperBridge/pull/280)
* chore: bump version to 0.6.0-dev1 and migrate changelogs to web documentation by @D4vidDf in [#281](https://github.com/D4vidDf/HyperBridge/pull/281)
* Epic/283: integrate features and enhancements from sykeptical fork into hyper bridge v060 by @D4vidDf in [#300](https://github.com/D4vidDf/HyperBridge/pull/300)
* Feature/app config screen by @D4vidDf in [#301](https://github.com/D4vidDf/HyperBridge/pull/301)
* feat: Smart Action buttons — OTP copy, open link, dial, track parcel (#270) by @noelpatata2 in [#303](https://github.com/D4vidDf/HyperBridge/pull/303)
* fix: permanent island no longer stays hidden behind long-lived media/focus notifications (#255) by @noelpatata2 in [#304](https://github.com/D4vidDf/HyperBridge/pull/304)
* feat(diagnostics): record silent drops, new islands and system removals by @noelpatata2 in [#308](https://github.com/D4vidDf/HyperBridge/pull/308)
* fix(i18n): restore broken special characters across translations (#309) by @D4vidDf in [#311](https://github.com/D4vidDf/HyperBridge/pull/311)
* fix: island TTL for message/standard islands now follows Auto-hide (#278) by @D4vidDf in [#312](https://github.com/D4vidDf/HyperBridge/pull/312)
* update dev branch by @D4vidDf in [#313](https://github.com/D4vidDf/HyperBridge/pull/313)
* feat(settings): add System Islands & Enhancements credit and update Spanish localizations by @D4vidDf in [#314](https://github.com/D4vidDf/HyperBridge/pull/314)
* refactor(ui): overhaul settings screens layout, navigation customization, and smart action app picker by @D4vidDf in [#315](https://github.com/D4vidDf/HyperBridge/pull/315)
* feat(smart-actions): Directions button for shared map links (#270) by @noelpatata2 in [#316](https://github.com/D4vidDf/HyperBridge/pull/316)
* feat(ui): introduce `FeaturedNotificationWarningBanner` and move warning UI to `ActiveAppsPage` by @D4vidDf in [#317](https://github.com/D4vidDf/HyperBridge/pull/317)
* feat(smart-actions): Directions button for street addresses (#270) by @noelpatata2 in [#318](https://github.com/D4vidDf/HyperBridge/pull/318)
* ci: add GitHub Actions workflow for PR test gating and debug APK artifact (#349) by @D4vidDf in [#352](https://github.com/D4vidDf/HyperBridge/pull/352)
* feat(translators): Custom Translators Framework (.htrans), Visual Editor, Dynamic Engine, Theme Bundling & SAF Sharing (#271) by @D4vidDf in [#353](https://github.com/D4vidDf/HyperBridge/pull/353)
* feat: add system update island integration and customization settings by @D4vidDf in [#365](https://github.com/D4vidDf/HyperBridge/pull/365)
* fix: message island tap opens the app again on Android 15+ (#359) by @noelpatata in [#366](https://github.com/D4vidDf/HyperBridge/pull/366)
* fix: only group bridged islands on Android 16+, where force grouping exists (#358) by @noelpatata in [#368](https://github.com/D4vidDf/HyperBridge/pull/368)
* feat: add RAW_PARAM_V2 presentation mode with custom variables and actions by @D4vidDf in [#369](https://github.com/D4vidDf/HyperBridge/pull/369)
* fix: drop the island group summary once no island is left (#372) by @noelpatata in [#373](https://github.com/D4vidDf/HyperBridge/pull/373)
* fix: message island tap opens the app through an activity, not a broadcast trampoline (#371, #382) by @noelpatata in [#386](https://github.com/D4vidDf/HyperBridge/pull/386)
* feat(design): Visual Island Template Composer with 10 official HyperOS templates, Design Hub Bento Grid & Design Manager (#272, #327, #383, #385) by @D4vidDf in [#390](https://github.com/D4vidDf/HyperBridge/pull/390)
* fix: ensure small and big island visibility on HyperOS 4 Beta by setting dismissible to false by @D4vidDf in [#393](https://github.com/D4vidDf/HyperBridge/pull/393)
* refactor(strings): optimize string resources for Crowdin quota and streamline documentation guides by @D4vidDf in [#399](https://github.com/D4vidDf/HyperBridge/pull/399)
* fix(messaging): support AndroidX MessagingStyle avatars and prevent photo tinting (#395) by @D4vidDf in [#406](https://github.com/D4vidDf/HyperBridge/pull/406)
* fix(call): match mute/unmute keywords as whole words by @noelpatata in [#408](https://github.com/D4vidDf/HyperBridge/pull/408)
* PR: KWGT-Style Micro-Widgets Studio & Spatial Island Builder (#273, Phase 5) by @D4vidDf in [#411](https://github.com/D4vidDf/HyperBridge/pull/411)
* fix(progress): a discount percentage is not download progress (#408 follow-up) by @noelpatata in [#412](https://github.com/D4vidDf/HyperBridge/pull/412)
* feat: custom design translator persistence, file association import modals, and full backup support for translators/designs by @D4vidDf in [#413](https://github.com/D4vidDf/HyperBridge/pull/413)
* fix: decouple widget ID and assets when duplicating a custom design by @D4vidDf in [#414](https://github.com/D4vidDf/HyperBridge/pull/414)
* feat(translator): customizable compact pill media order and custom widget island styling by @D4vidDf in [#415](https://github.com/D4vidDf/HyperBridge/pull/415)
* feat(translator): add 'float only on first alert' toggle to suppress repeated heads-up pop-ups on updates by @D4vidDf in [#416](https://github.com/D4vidDf/HyperBridge/pull/416)
* chore: update SDK versions, dependencies, and Material 3 theme configuration by @D4vidDf in [#418](https://github.com/D4vidDf/HyperBridge/pull/418)
* feat(studio): update button shape selector options and add shape serialization test by @D4vidDf in [#419](https://github.com/D4vidDf/HyperBridge/pull/419)
* fix(nav): preserve navigation stack and home screen tab across configuration changes by @D4vidDf in [#420](https://github.com/D4vidDf/HyperBridge/pull/420)
* feat(system): charging status island by @noelpatata in [#424](https://github.com/D4vidDf/HyperBridge/pull/424)
* feat(charging): add customizable layout design options and live preview for charging island by @D4vidDf in [#426](https://github.com/D4vidDf/HyperBridge/pull/426)
* feat(design): link featured banner cards to showcase pages by @D4vidDf in [#427](https://github.com/D4vidDf/HyperBridge/pull/427)
* feat(design): redesign share bottom sheet with static previews, export selector, and optional linked translator by @D4vidDf in [#428](https://github.com/D4vidDf/HyperBridge/pull/428)
* feat(ui): redesign Design & Translator Manager cards with overflow menu and delete confirmation by @D4vidDf in [#429](https://github.com/D4vidDf/HyperBridge/pull/429)
* feat(system): USB and wireless debugging island by @noelpatata in [#430](https://github.com/D4vidDf/HyperBridge/pull/430)
* feat(vpn): introduce VPN Island customization screen, detection modes by @D4vidDf in [#431](https://github.com/D4vidDf/HyperBridge/pull/431)
* refactor(island): remove custom micro-widget binding and source management from permanent island by @D4vidDf in [#432](https://github.com/D4vidDf/HyperBridge/pull/432)
* feat(translator): add show on lock screen behavior override and dynamic property switching by @D4vidDf in [#433](https://github.com/D4vidDf/HyperBridge/pull/433)
* feat(packaging): introduce .hscheme format and standardize package file validation by @D4vidDf in [#443](https://github.com/D4vidDf/HyperBridge/pull/443)
* feat(studio): support custom font imports and revamp palette and font family pickers by @D4vidDf in [#446](https://github.com/D4vidDf/HyperBridge/pull/446)
* feat(widget): render custom fonts to bitmap, support button typefaces, and improve font resolution by @D4vidDf in [#447](https://github.com/D4vidDf/HyperBridge/pull/447)
* feat(charging): introduce charging speed display mode, dual-cell wattage support, and Xiaomi charge time estimation by @D4vidDf in [#448](https://github.com/D4vidDf/HyperBridge/pull/448)
* feat(design): enable custom design creation via Widget Studio from add design flow by @D4vidDf in [#449](https://github.com/D4vidDf/HyperBridge/pull/449)
* feat(studio): add transparent background support and per-container color scheme overrides by @D4vidDf in [#451](https://github.com/D4vidDf/HyperBridge/pull/451)
* feat(widget): support picture backgrounds on root canvas and improve notification visual resolution by @D4vidDf in [#452](https://github.com/D4vidDf/HyperBridge/pull/452)
* feat: adaptive UI foundation for tablets, foldables, and landscape screens (Part 1) by @D4vidDf in [#453](https://github.com/D4vidDf/HyperBridge/pull/453)
* feat(theme): modernize Theme Manager with Material 3 Expressive list items and named file sharing by @D4vidDf in [#454](https://github.com/D4vidDf/HyperBridge/pull/454)
* feat(theme): adaptive split-pane and cascading panes UI for Theme Creator on tablets and foldables by @D4vidDf in [#455](https://github.com/D4vidDf/HyperBridge/pull/455)
* feat(studio): introduce adaptive 3-column layout, canvas panning, and fluid viewport adjustments by @D4vidDf in [#456](https://github.com/D4vidDf/HyperBridge/pull/456)
* feat(studio): introduce preview placeholder customization, live preview rendering, and package bundling by @D4vidDf in [#457](https://github.com/D4vidDf/HyperBridge/pull/457)
* refactor(studio): extract ImageConfigSelectorCard for image source and configuration by @D4vidDf in [#458](https://github.com/D4vidDf/HyperBridge/pull/458)
* feat(translator): introduce adaptive split-pane layout and cascading navigation in translator editor by @D4vidDf in [#460](https://github.com/D4vidDf/HyperBridge/pull/460)
* feat(translator): introduce granular pill slot customization, contextual right designs, and media counter modes by @D4vidDf in [#463](https://github.com/D4vidDf/HyperBridge/pull/463)
* fix(translator): restore standard and message translators to rc1 pill design by @D4vidDf in [#466](https://github.com/D4vidDf/HyperBridge/pull/466)
* docs: update README for 0.6.0 and refresh screenshots by @D4vidDf in [#467](https://github.com/D4vidDf/HyperBridge/pull/467)
* fix(translator): use sameWidthDigitInfo for media counter to prevent island resizing by @D4vidDf in [#470](https://github.com/D4vidDf/HyperBridge/pull/470)
* feat(translator): add configurable timer start mode and direction for custom translators by @D4vidDf in [#471](https://github.com/D4vidDf/HyperBridge/pull/471)
* Potential fix for code scanning alert no. 1: Workflow does not contain permissions by @D4vidDf in [#475](https://github.com/D4vidDf/HyperBridge/pull/475)
* fix: permanent island stays hidden while a media player is playing (#445) by @noelpatata in [#476](https://github.com/D4vidDf/HyperBridge/pull/476)
* fix(progress): ongoing browser notifications are not download progress (#231) by @noelpatata in [#477](https://github.com/D4vidDf/HyperBridge/pull/477)
* feat(settings): add "Less in landscape" option to skip the heads-up popup when rotated by @noelpatata in [#478](https://github.com/D4vidDf/HyperBridge/pull/478)
* fix(privacy): keep bridge notifications off the lock screen when the source is hidden there by @noelpatata in [#479](https://github.com/D4vidDf/HyperBridge/pull/479)
* i18n(es): add Spanish translations for landscape float setting and troubleshooting by @D4vidDf in [#483](https://github.com/D4vidDf/HyperBridge/pull/483)
* feat(system): privacy indicators island for mic and camera in use (#481) by @noelpatata in [#486](https://github.com/D4vidDf/HyperBridge/pull/486)
* fix(call): end the call island when the app rewrites the call into a follow-up (#226) by @noelpatata in [#487](https://github.com/D4vidDf/HyperBridge/pull/487)
* fix(call,nav): call and navigation islands outlive HyperOS's 1 h default (#168) by @noelpatata in [#488](https://github.com/D4vidDf/HyperBridge/pull/488)
* fix: the bridge notification repeats the source when the island is not drawn (#485) by @noelpatata in [#489](https://github.com/D4vidDf/HyperBridge/pull/489)
* feat(privacy): add indicator style (icon vs dot) and text visibility customization options by @D4vidDf in [#491](https://github.com/D4vidDf/HyperBridge/pull/491)
* fix: resolve WhatsApp shade duplication, unlock flicker with multiple messages, and media seek counter by @D4vidDf in [#492](https://github.com/D4vidDf/HyperBridge/pull/492)
* release: HyperBridge v0.6.0 Stable by @D4vidDf in [#484](https://github.com/D4vidDf/HyperBridge/pull/484)

---

### 💖 Community & Credits

A heartfelt thank you to everyone who contributed code, translations, testing, and feedback during this milestone:
* **[Sykeptical](https://github.com/sykeptical)** for foundational Screen Recording IPC controls, VPN integration, and messaging deduplication concepts.
* **@noelpatata / @noelpatata2** for Smart Action buttons, Privacy Indicators island, USB/wireless debugging island, charging status island, "Less in landscape" mode, lock screen privacy, and call/navigation lifecycle fixes.
* **@alexkoala** and **@solom185** for localized translations.
* All our testers and Community Showcase creators on Discord and GitHub.

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.7...v0.6.0

---

## HyperBridge v0.6.0: The Spatial & Customization Update 🚀

Welcome to the official, stable release of **HyperBridge v0.6.0**! 🎉

**v0.6.0** is our largest and most transformative release to date. Over multiple development and beta iterations, HyperBridge has evolved from a notification bridge into a full-fledged **spatial micro-widget studio**, an open **custom translator engine**, and an **adaptive large-screen companion** for Xiaomi HyperOS.

Whether you want to build custom KWGT-style Dynamic Island widgets, localize and customize any app’s notifications with regex, or monitor real-time charging, privacy indicators (camera/microphone), screen recordings, and VPN sessions, 0.6.0 gives you total control.

---

### 🌟 Headline Highlights

#### 🎨 1. Studio Design & Spatial Micro-Widgets (KWGT-Style)
Build, customize, and bind interactive micro-widgets that render directly into your HyperOS Super Island as native Android views (`RemoteViews`):
* **Layer-Based Node Tree**: Arrange, group, and style containers (`Row`, `Column`, `Box`) alongside content elements (`Text`, `Button`, `Image`, `Progress`, `Shape`).
* **Spatial Sizing Modes**: Design layouts optimized for all island dimensions: **Small**, **Medium**, **Large**, **Extra-Large**, and **Snapshot**.
* **Dynamic Tokens & Formulas**: Bind live notification payloads (`{notif.title}`, `{notif.text}`), media playback tokens (`{media.remaining}`), device telemetry (`{device.battery}`), variables, and conditional formulas.
* **Conditional Visibility (`showIf`)**: Display elements conditionally (e.g., show progress only during active downloads, or render buttons only when an inline reply is present).
* **Interactive Button Triggers**: Trigger notification actions, smart actions, inline replies, media controls, or custom deep links directly from island buttons, featuring stateful icon overrides (e.g. dynamic play/pause swaps).
* **Typography & Fonts**: Import custom TTF/OTF fonts directly into the studio, rendered to high-resolution bitmaps for crisp display.
* **Styling Freedom**: Transparent root canvas support, per-container theme overrides, and root picture backgrounds.
* **Live Scenario Switcher**: Stress-test your design right inside the editor against simulated audio playback, OTP messages, downloads, and incoming calls.
* **Portable `.hwidget` Packaging**: One-tap export, file association import modals, and full system backup integration.

📖 **Learn More in the Docs:**
* [Widget Studio Overview & Editor Guide](https://hyper-bridge.app/docs/widget-studio/custom-widget-studio/)
* [Widget Elements & Node Properties](https://hyper-bridge.app/docs/widget-studio/custom-widget-elements/)
* [Dynamic Tokens, Formulas & `showIf` Conditions](https://hyper-bridge.app/docs/widget-studio/custom-widget-formulas-conditions/)
* [Custom Widget Color Schemes & Overrides](https://hyper-bridge.app/docs/customization/custom-widget-color-schemes/)
* [`.hwidget` Files, Bundling & Packaging](https://hyper-bridge.app/docs/widget-studio/custom-widget-files-packaging/)

---

#### 🧩 2. Custom Translators Framework (`.htrans`) & RAW_PARAM_V2
Take complete control over how third-party app notifications display on the Super Island:
* **Built-in Visual Translator Editor**: Create and test custom rules without waiting for app updates.
* **Flexible Matching**: Regex pattern extraction, dynamic variable mapping, custom action assignment, and theme bindings.
* **Granular Pill Slot Customization & Contextual Extractions**: Choose custom left-slot graphics/text and categorized right-slot modes—including Smart Auto-Detect, 2FA/OTP codes, Flight & Boarding Pass details, unread chat badges (`+3`), progress percentages, and elapsed vs. remaining media playback counters (scoped strictly to custom translators to preserve the classic built-in pill layout).
* **Configurable Timers & Stopwatches**: Dedicated timer start reference modes (*Automatic*, *First Detected*, or *Notification Timestamp*) and count-up/count-down direction for voice calls, gaming sessions, and ongoing notifications without native chronometers.
* **`RAW_PARAM_V2` Super Island Contracts**: Advanced creators can bypass standard templates and construct native HyperOS JSON contracts with dual island layouts (`smallIslandArea` & `bigIslandArea`), `coverInfo`, `progressInfo`, `chatInfo`, `baseInfo`, and `bgInfo`.
* **Lock Screen Adaptation & Privacy**: Dedicated "Show on lock screen" toggle dynamically switching `islandProperty` (0 while locked, 1 unlocked) for keyguard visibility, while strictly respecting system lock screen privacy settings when source notifications hide sensitive content.
* **Alert & Orientation Control**: "Float only on first alert" toggle to suppress repeated heads-up popups on frequently updating progress notifications, plus **"Less in Landscape" Mode** to skip heads-up popups while rotated in landscape orientation.
* **SAF Import/Export**: Bundle and share standalone `.htrans` and `.htrans.zip` packages across devices.

📖 **Learn More in the Docs:**
* [Custom Translators Guide & Visual Editor](https://hyper-bridge.app/docs/customization/custom-translators/)
* [`.htrans` & `RAW_PARAM_V2` Technical Specification](https://hyper-bridge.app/docs/advanced/translators-specification/)
* [App Settings & Notification Behavior](https://hyper-bridge.app/docs/getting-started/app-settings/)

---

#### 📱 3. Adaptive Redesign for Large Screens, Foldables & DeX
Built on modern Window Size Class paradigms to make optimal use of tablets, foldables, and landscape screens:
* **Adaptive 3-Column Studio Workspace**: Panning canvas with fluid viewport adjustments and dedicated side toolbars.
* **Split-Pane & Cascading Panes in Theme Creator**: Inspect theme configurations on one side while tweaking color tokens and components on the other.
* **Dual-Pane Translator Experience**: Cascading navigation for accelerated string localization and translation testing.

📖 **Learn More in the Docs:**
* [Adaptive UI for Tablets, Foldables & Large Screens](https://hyper-bridge.app/docs/getting-started/adaptive-large-screens/)

---

#### ⚡ 4. Context-Aware Smart Action Buttons
Intelligent inline buttons extracted directly from incoming notifications:
* **One-Tap OTP Copy**: Automatically extracts SMS verification codes and one-time passwords for instant clipboard copying.
* **Open Links & Dial Numbers**: Detects URLs and telephone numbers in messages for one-tap browser launching or dialing.
* **Track Parcels**: Automatically identifies carrier tracking codes for immediate delivery lookups.
* **Turn-by-Turn Directions**: Recognizes shared map links and physical street addresses to launch route navigation immediately.
* **M3 Expressive App Exclusion Picker**: Filter and whitelist/blacklist apps with search controls.

📖 **Learn More in the Docs:**
* [Context-Aware Smart Actions Guide](https://hyper-bridge.app/docs/features/smart-actions/)
* [Contributing Smart Action Languages & Patterns](https://hyper-bridge.app/docs/contributing/smart-actions-languages/)

---

#### 🏝️ 5. New System Islands & Telemetry
Expanded native integration for core device features without requiring root:
* **Privacy Indicators Island**: Live island indicators for active microphone and camera usage, featuring customizable indicator styles (sensor icons vs. minimalist colored dots), optional status text for an ultra-compact pill appearance, and real-time preview.
* **System Charging Island**: Real-time charging status island with customizable layout designs, live previews, dedicated charging speed display mode, dual-cell battery wattage calculation, and vendor-specific charge time estimation for Xiaomi devices.
* **Screen Recording Controls**: Direct IPC connection to Xiaomi Screen Recorder (`com.miui.screenrecorder`) to pause, resume, and stop recordings from the island, complete with post-save preview banners.
* **VPN Connectivity**: System-level network observer tracking live duration, country flags, one-tap disconnection, provider priority sorting, and Cloudflare WARP adapter support.
* **USB & Wireless Debugging**: Automatic status island indicating active ADB debugging sessions.
* **System Updates**: Native Super Island integration for tracking download and installation progress of Xiaomi system updates.

📖 **Learn More in the Docs:**
* [System Apps & Telemetry Islands Guide](https://hyper-bridge.app/docs/features/system-apps/)
* [Dynamic Islands Overview](https://hyper-bridge.app/docs/features/dynamic-islands/)

---

#### 🌟 6. Community Showcase & Theming Ecosystem
* **Community Showcase Platform**: Browse and install community creations at [hyper-bridge.app/showcase/](https://hyper-bridge.app/showcase/), with in-app featured banner links.
* **`.hscheme` Packaging Format**: Standardized color scheme packaging specification with strict validation for dependable sharing.
* **Material 3 Expressive Theme Manager**: Redesigned theme screen with smooth list animations and named file sharing.
* **10 Official HyperOS Templates**: Compose layouts using official Xiaomi island designs (delivery tracking, boarding pass, progress transfer, call card, media capsule, etc.).
* **Bento Grid Design Screen**: Unified navigation for Themes, Island Widgets, Custom Designs, and Smart Translators.

📖 **Learn More in the Docs:**
* [Design Hub Overview](https://hyper-bridge.app/docs/customization/design-hub/)
* [Custom Designs & Official HyperOS Templates](https://hyper-bridge.app/docs/features/custom-designs/)
* [Theme Creator & Color Schemes](https://hyper-bridge.app/docs/customization/theme-creator/)
* [`.hscheme` Theme Packaging Specification](https://hyper-bridge.app/docs/advanced/theme-packaging-spec/)
* [Community Showcase Guide](https://hyper-bridge.app/docs/customization/community-showcase/) & [How to Submit Creations](https://hyper-bridge.app/docs/contributing/showcase-submission/)

---

#### ⚡ 7. Performance & Notification Engine 2.0
* **Zero-Latency In-Memory Dispatch**: Preference reads on the notification hot path moved to cached StateFlows, eliminating SQLite/DataStore I/O bottlenecks.
* **Generation Gating & Expiry Registry**: `SourceProcessingGeneration` and `ExpiredIslandRegistry` eliminate notification race conditions, ghost islands, and flickering.
* **Messaging, Shade & Unlock Reliability**: Presentation family tracking resolves group chat bursts ("chat storms") across WhatsApp, Telegram, and Signal, while fixing shade duplication, missing dismiss/reply behaviors, unlock flicker with multiple pending messages, and fallback notification duplication when an island cannot be drawn.
* **AndroidX `MessagingStyle` Avatars**: Profile pictures render cleanly without being incorrectly tinted by system theme colors.
* **Monospaced Media Counters & Seek Sync**: Integrated Xiaomi HyperOS native `sameWidthDigitInfo` on Big Island to prevent visual jitter and island resizing during track playback, alongside accurate seek/scrub counter synchronization.
* **Call & Navigation Lifetimes**: Classifies Incoming, Ongoing, Held, and Ending call states with whole-word mute/unmute keyword matching, cleanly tears down call islands when rewritten into ended/missed follow-ups, and extends call and navigation island lifetimes beyond HyperOS's 1-hour default limit.
* **Permanent Island & Progress Accuracy**: Yields momentarily to native focus notifications before gracefully restoring, remains visible while media is actively playing, and prevents discount percentages or ongoing browser notifications from falsely triggering download progress bars.
* **HyperOS 4 Beta Compatibility**: Guarantees island visibility by ensuring `dismissible: false` parameters are explicitly applied.
* **Direct App Launching**: Messaging capsules launch target apps via direct activity intents, eliminating trampoline delays.

📖 **Learn More in the Docs:**
* [Permanent Island Configuration](https://hyper-bridge.app/docs/features/permanent-island/)
* [Inline Reply & Messaging Islands](https://hyper-bridge.app/docs/features/inline-reply/)
* [Diagnostics & Notification Event Tracking](https://hyper-bridge.app/docs/troubleshooting/diagnostics/)
* [Full HyperBridge Documentation Portal](https://hyper-bridge.app/docs/)

---

### 📋 What's Changed Across the 0.6.0 Milestone

* l10n: Update Korean translation by @alexkoala in [#276](https://github.com/D4vidDf/HyperBridge/pull/276)
* feat(i18n): add comprehensive Arabic language translation by @solom185 in [#280](https://github.com/D4vidDf/HyperBridge/pull/280)
* chore: bump version to 0.6.0-dev1 and migrate changelogs to web documentation by @D4vidDf in [#281](https://github.com/D4vidDf/HyperBridge/pull/281)
* Epic/283: integrate features and enhancements from sykeptical fork into hyper bridge v060 by @D4vidDf in [#300](https://github.com/D4vidDf/HyperBridge/pull/300)
* Feature/app config screen by @D4vidDf in [#301](https://github.com/D4vidDf/HyperBridge/pull/301)
* feat: Smart Action buttons — OTP copy, open link, dial, track parcel (#270) by @noelpatata2 in [#303](https://github.com/D4vidDf/HyperBridge/pull/303)
* fix: permanent island no longer stays hidden behind long-lived media/focus notifications (#255) by @noelpatata2 in [#304](https://github.com/D4vidDf/HyperBridge/pull/304)
* feat(diagnostics): record silent drops, new islands and system removals by @noelpatata2 in [#308](https://github.com/D4vidDf/HyperBridge/pull/308)
* fix(i18n): restore broken special characters across translations (#309) by @D4vidDf in [#311](https://github.com/D4vidDf/HyperBridge/pull/311)
* fix: island TTL for message/standard islands now follows Auto-hide (#278) by @D4vidDf in [#312](https://github.com/D4vidDf/HyperBridge/pull/312)
* update dev branch by @D4vidDf in [#313](https://github.com/D4vidDf/HyperBridge/pull/313)
* feat(settings): add System Islands & Enhancements credit and update Spanish localizations by @D4vidDf in [#314](https://github.com/D4vidDf/HyperBridge/pull/314)
* refactor(ui): overhaul settings screens layout, navigation customization, and smart action app picker by @D4vidDf in [#315](https://github.com/D4vidDf/HyperBridge/pull/315)
* feat(smart-actions): Directions button for shared map links (#270) by @noelpatata2 in [#316](https://github.com/D4vidDf/HyperBridge/pull/316)
* feat(ui): introduce `FeaturedNotificationWarningBanner` and move warning UI to `ActiveAppsPage` by @D4vidDf in [#317](https://github.com/D4vidDf/HyperBridge/pull/317)
* feat(smart-actions): Directions button for street addresses (#270) by @noelpatata2 in [#318](https://github.com/D4vidDf/HyperBridge/pull/318)
* ci: add GitHub Actions workflow for PR test gating and debug APK artifact (#349) by @D4vidDf in [#352](https://github.com/D4vidDf/HyperBridge/pull/352)
* feat(translators): Custom Translators Framework (.htrans), Visual Editor, Dynamic Engine, Theme Bundling & SAF Sharing (#271) by @D4vidDf in [#353](https://github.com/D4vidDf/HyperBridge/pull/353)
* feat: add system update island integration and customization settings by @D4vidDf in [#365](https://github.com/D4vidDf/HyperBridge/pull/365)
* fix: message island tap opens the app again on Android 15+ (#359) by @noelpatata in [#366](https://github.com/D4vidDf/HyperBridge/pull/366)
* fix: only group bridged islands on Android 16+, where force grouping exists (#358) by @noelpatata in [#368](https://github.com/D4vidDf/HyperBridge/pull/368)
* feat: add RAW_PARAM_V2 presentation mode with custom variables and actions by @D4vidDf in [#369](https://github.com/D4vidDf/HyperBridge/pull/369)
* fix: drop the island group summary once no island is left (#372) by @noelpatata in [#373](https://github.com/D4vidDf/HyperBridge/pull/373)
* fix: message island tap opens the app through an activity, not a broadcast trampoline (#371, #382) by @noelpatata in [#386](https://github.com/D4vidDf/HyperBridge/pull/386)
* feat(design): Visual Island Template Composer with 10 official HyperOS templates, Design Hub Bento Grid & Design Manager (#272, #327, #383, #385) by @D4vidDf in [#390](https://github.com/D4vidDf/HyperBridge/pull/390)
* fix: ensure small and big island visibility on HyperOS 4 Beta by setting dismissible to false by @D4vidDf in [#393](https://github.com/D4vidDf/HyperBridge/pull/393)
* refactor(strings): optimize string resources for Crowdin quota and streamline documentation guides by @D4vidDf in [#399](https://github.com/D4vidDf/HyperBridge/pull/399)
* fix(messaging): support AndroidX MessagingStyle avatars and prevent photo tinting (#395) by @D4vidDf in [#406](https://github.com/D4vidDf/HyperBridge/pull/406)
* fix(call): match mute/unmute keywords as whole words by @noelpatata in [#408](https://github.com/D4vidDf/HyperBridge/pull/408)
* PR: KWGT-Style Micro-Widgets Studio & Spatial Island Builder (#273, Phase 5) by @D4vidDf in [#411](https://github.com/D4vidDf/HyperBridge/pull/411)
* fix(progress): a discount percentage is not download progress (#408 follow-up) by @noelpatata in [#412](https://github.com/D4vidDf/HyperBridge/pull/412)
* feat: custom design translator persistence, file association import modals, and full backup support for translators/designs by @D4vidDf in [#413](https://github.com/D4vidDf/HyperBridge/pull/413)
* fix: decouple widget ID and assets when duplicating a custom design by @D4vidDf in [#414](https://github.com/D4vidDf/HyperBridge/pull/414)
* feat(translator): customizable compact pill media order and custom widget island styling by @D4vidDf in [#415](https://github.com/D4vidDf/HyperBridge/pull/415)
* feat(translator): add 'float only on first alert' toggle to suppress repeated heads-up pop-ups on updates by @D4vidDf in [#416](https://github.com/D4vidDf/HyperBridge/pull/416)
* chore: update SDK versions, dependencies, and Material 3 theme configuration by @D4vidDf in [#418](https://github.com/D4vidDf/HyperBridge/pull/418)
* feat(studio): update button shape selector options and add shape serialization test by @D4vidDf in [#419](https://github.com/D4vidDf/HyperBridge/pull/419)
* fix(nav): preserve navigation stack and home screen tab across configuration changes by @D4vidDf in [#420](https://github.com/D4vidDf/HyperBridge/pull/420)
* feat(system): charging status island by @noelpatata in [#424](https://github.com/D4vidDf/HyperBridge/pull/424)
* feat(charging): add customizable layout design options and live preview for charging island by @D4vidDf in [#426](https://github.com/D4vidDf/HyperBridge/pull/426)
* feat(design): link featured banner cards to showcase pages by @D4vidDf in [#427](https://github.com/D4vidDf/HyperBridge/pull/427)
* feat(design): redesign share bottom sheet with static previews, export selector, and optional linked translator by @D4vidDf in [#428](https://github.com/D4vidDf/HyperBridge/pull/428)
* feat(ui): redesign Design & Translator Manager cards with overflow menu and delete confirmation by @D4vidDf in [#429](https://github.com/D4vidDf/HyperBridge/pull/429)
* feat(system): USB and wireless debugging island by @noelpatata in [#430](https://github.com/D4vidDf/HyperBridge/pull/430)
* feat(vpn): introduce VPN Island customization screen, detection modes by @D4vidDf in [#431](https://github.com/D4vidDf/HyperBridge/pull/431)
* refactor(island): remove custom micro-widget binding and source management from permanent island by @D4vidDf in [#432](https://github.com/D4vidDf/HyperBridge/pull/432)
* feat(translator): add show on lock screen behavior override and dynamic property switching by @D4vidDf in [#433](https://github.com/D4vidDf/HyperBridge/pull/433)
* feat(packaging): introduce .hscheme format and standardize package file validation by @D4vidDf in [#443](https://github.com/D4vidDf/HyperBridge/pull/443)
* feat(studio): support custom font imports and revamp palette and font family pickers by @D4vidDf in [#446](https://github.com/D4vidDf/HyperBridge/pull/446)
* feat(widget): render custom fonts to bitmap, support button typefaces, and improve font resolution by @D4vidDf in [#447](https://github.com/D4vidDf/HyperBridge/pull/447)
* feat(charging): introduce charging speed display mode, dual-cell wattage support, and Xiaomi charge time estimation by @D4vidDf in [#448](https://github.com/D4vidDf/HyperBridge/pull/448)
* feat(design): enable custom design creation via Widget Studio from add design flow by @D4vidDf in [#449](https://github.com/D4vidDf/HyperBridge/pull/449)
* feat(studio): add transparent background support and per-container color scheme overrides by @D4vidDf in [#451](https://github.com/D4vidDf/HyperBridge/pull/451)
* feat(widget): support picture backgrounds on root canvas and improve notification visual resolution by @D4vidDf in [#452](https://github.com/D4vidDf/HyperBridge/pull/452)
* feat: adaptive UI foundation for tablets, foldables, and landscape screens (Part 1) by @D4vidDf in [#453](https://github.com/D4vidDf/HyperBridge/pull/453)
* feat(theme): modernize Theme Manager with Material 3 Expressive list items and named file sharing by @D4vidDf in [#454](https://github.com/D4vidDf/HyperBridge/pull/454)
* feat(theme): adaptive split-pane and cascading panes UI for Theme Creator on tablets and foldables by @D4vidDf in [#455](https://github.com/D4vidDf/HyperBridge/pull/455)
* feat(studio): introduce adaptive 3-column layout, canvas panning, and fluid viewport adjustments by @D4vidDf in [#456](https://github.com/D4vidDf/HyperBridge/pull/456)
* feat(studio): introduce preview placeholder customization, live preview rendering, and package bundling by @D4vidDf in [#457](https://github.com/D4vidDf/HyperBridge/pull/457)
* refactor(studio): extract ImageConfigSelectorCard for image source and configuration by @D4vidDf in [#458](https://github.com/D4vidDf/HyperBridge/pull/458)
* feat(translator): introduce adaptive split-pane layout and cascading navigation in translator editor by @D4vidDf in [#460](https://github.com/D4vidDf/HyperBridge/pull/460)
* feat(translator): introduce granular pill slot customization, contextual right designs, and media counter modes by @D4vidDf in [#463](https://github.com/D4vidDf/HyperBridge/pull/463)
* fix(translator): restore standard and message translators to rc1 pill design by @D4vidDf in [#466](https://github.com/D4vidDf/HyperBridge/pull/466)
* docs: update README for 0.6.0 and refresh screenshots by @D4vidDf in [#467](https://github.com/D4vidDf/HyperBridge/pull/467)
* fix(translator): use sameWidthDigitInfo for media counter to prevent island resizing by @D4vidDf in [#470](https://github.com/D4vidDf/HyperBridge/pull/470)
* feat(translator): add configurable timer start mode and direction for custom translators by @D4vidDf in [#471](https://github.com/D4vidDf/HyperBridge/pull/471)
* Potential fix for code scanning alert no. 1: Workflow does not contain permissions by @D4vidDf in [#475](https://github.com/D4vidDf/HyperBridge/pull/475)
* fix: permanent island stays hidden while a media player is playing (#445) by @noelpatata in [#476](https://github.com/D4vidDf/HyperBridge/pull/476)
* fix(progress): ongoing browser notifications are not download progress (#231) by @noelpatata in [#477](https://github.com/D4vidDf/HyperBridge/pull/477)
* feat(settings): add "Less in landscape" option to skip the heads-up popup when rotated by @noelpatata in [#478](https://github.com/D4vidDf/HyperBridge/pull/478)
* fix(privacy): keep bridge notifications off the lock screen when the source is hidden there by @noelpatata in [#479](https://github.com/D4vidDf/HyperBridge/pull/479)
* i18n(es): add Spanish translations for landscape float setting and troubleshooting by @D4vidDf in [#483](https://github.com/D4vidDf/HyperBridge/pull/483)
* release: HyperBridge v0.6.0 Stable by @D4vidDf in [#484](https://github.com/D4vidDf/HyperBridge/pull/484)
* feat(system): privacy indicators island for mic and camera in use (#481) by @noelpatata in [#486](https://github.com/D4vidDf/HyperBridge/pull/486)
* fix(call): end the call island when the app rewrites the call into a follow-up (#226) by @noelpatata in [#487](https://github.com/D4vidDf/HyperBridge/pull/487)
* fix(call,nav): call and navigation islands outlive HyperOS's 1 h default (#168) by @noelpatata in [#488](https://github.com/D4vidDf/HyperBridge/pull/488)
* fix: the bridge notification repeats the source when the island is not drawn (#485) by @noelpatata in [#489](https://github.com/D4vidDf/HyperBridge/pull/489)
* feat(privacy): add indicator style (icon vs dot) and text visibility customization options by @D4vidDf in [#491](https://github.com/D4vidDf/HyperBridge/pull/491)
* fix: resolve WhatsApp shade duplication, unlock flicker with multiple messages, and media seek counter by @D4vidDf in [#492](https://github.com/D4vidDf/HyperBridge/pull/492)

---

### 💖 Community & Credits
A heartfelt thank you to everyone who contributed code, translations, testing, and feedback during this milestone:
* **[Sykeptical](https://github.com/sykeptical)** for foundational Screen Recording IPC controls, VPN integration, and messaging deduplication concepts.
* **@noelpatata / @noelpatata2** for Smart Action buttons, Privacy Indicators island, USB/wireless debugging island, charging status island, "Less in landscape" mode, lock screen privacy, and call/navigation lifecycle fixes.
* **@alexkoala** and **@solom185** for localized translations.
* All our testers and Community Showcase creators on Discord and GitHub.

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.7...v0.6.0

---

## HyperBridge v0.6.0-rc5 🚀 — Fifth Release Candidate

### ✨ New Features & Enhancements

* **Privacy Indicators Island:**
  * Added live island indicators for microphone and camera usage ([#481](https://github.com/D4vidDf/HyperBridge/issues/481), [#486](https://github.com/D4vidDf/HyperBridge/pull/486)).
  * **Customization Options:** Choose between sensor icons or minimalist colored dots, toggle status text for an ultra-compact pill appearance, and preview your configuration in real-time ([#491](https://github.com/D4vidDf/HyperBridge/pull/491)).
  * **Lock Screen Privacy:** Bridge notifications now strictly respect lock screen privacy settings and hide sensitive content when the source app does ([#479](https://github.com/D4vidDf/HyperBridge/pull/479)).
* **"Less in Landscape" Mode:** Added an option to suppress heads-up floating popups while the device is in landscape orientation ([#478](https://github.com/D4vidDf/HyperBridge/pull/478)).
* **Extended Call & Navigation Lifetimes:** Added timeout extensions so call and navigation focus islands persist beyond HyperOS's 1-hour default auto-dismiss limit ([#168](https://github.com/D4vidDf/HyperBridge/issues/168), [#488](https://github.com/D4vidDf/HyperBridge/pull/488)).

### 🐛 Bug Fixes & Reliability

* **Messaging & Custom Translators:**
  * Fixed shade duplication and missing dismiss/reply behaviors for WhatsApp and other custom translators ([#492](https://github.com/D4vidDf/HyperBridge/pull/492)).
  * Resolved unlock flicker and disappearing notifications when unlocking the device with multiple pending messages ([#492](https://github.com/D4vidDf/HyperBridge/pull/492)).
* **Media Playback:**
  * Fixed media progress timer and seek counter desynchronization when scrubbing or seeking audio tracks ([#492](https://github.com/D4vidDf/HyperBridge/pull/492)).
  * Fixed permanent island staying hidden while a media player is actively playing ([#445](https://github.com/D4vidDf/HyperBridge/issues/445), [#476](https://github.com/D4vidDf/HyperBridge/pull/476)).
* **Island Teardown & Fallback Handling:**
  * Cleanly end call islands when an ongoing call notification is rewritten into an ended/missed follow-up ([#226](https://github.com/D4vidDf/HyperBridge/issues/226), [#487](https://github.com/D4vidDf/HyperBridge/pull/487)).
  * Fixed bridge notifications repeating source content when the island cannot be drawn by HyperOS ([#485](https://github.com/D4vidDf/HyperBridge/issues/485), [#489](https://github.com/D4vidDf/HyperBridge/pull/489)).
  * Prevented ongoing browser notifications from falsely triggering download progress bars ([#231](https://github.com/D4vidDf/HyperBridge/issues/231), [#477](https://github.com/D4vidDf/HyperBridge/pull/477)).

### 🌐 Localization

* **Spanish (es):** Added and updated Spanish translations for landscape mode settings, privacy indicators, and troubleshooting ([#483](https://github.com/D4vidDf/HyperBridge/pull/483)).

### ⚙️ CI & Development

* Added automated GitHub Actions workflow for PR test gating and debug APK artifact uploads ([#349](https://github.com/D4vidDf/HyperBridge/pull/349)).
* Configured explicit workflow read permissions to resolve code scanning alerts ([#475](https://github.com/D4vidDf/HyperBridge/pull/475)).

---

### What's Changed
* ci: add GitHub Actions workflow for PR test gating and debug APK arti… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/349
* Potential fix for code scanning alert no. 1: Workflow does not contain permissions by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/475
* fix: permanent island stays hidden while a media player is playing (#445) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/476
* fix(progress): ongoing browser notifications are not download progress (#231) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/477
* feat(settings): add "Less in landscape" option to skip the heads-up popup when rotated by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/478
* i18n(es): add Spanish translations for landscape float setting and tr… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/483
* fix: the bridge notification repeats the source when the island is not drawn (#485) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/489
* fix(call): end the call island when the app rewrites the call into a follow-up (#226) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/487
* feat(system): privacy indicators island for mic and camera in use (#481) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/486
* feat(privacy): add indicator style (icon vs dot) and text visibility customization options by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/491
* fix(privacy): keep bridge notifications off the lock screen when the source is hidden there by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/479
* fix(call,nav): call and navigation islands outlive HyperOS's 1 h default (#168) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/488
* fix: resolve WhatsApp shade duplication, unlock flicker with multiple messages, and media seek counter by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/492

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc4...v0.6.0-rc5

---

## HyperBridge v0.6.0-rc4 🚀 — Fourth Release Candidate

Welcome to the **fourth Release Candidate of HyperBridge 0.6.0**! 🚀

As we approach the final 0.6.0 release, this release candidate brings important improvements to media time tracking and live elapsed timers in Custom Translators, alongside documentation polish and refreshed multi-language translations.

---

### ✨ Features & Improvements

* **Configurable Timers & Stopwatches for Custom Translators ([#468](https://github.com/D4vidDf/HyperBridge/issues/468), [#471](https://github.com/D4vidDf/HyperBridge/pull/471)):**
  * Added dedicated timer configuration options under **Progress & Timing** and on the **Compact Pill Right Slot** when `Timer` is selected.
  * **Start Reference Modes:** Choose between *Automatic (From Notification)*, *First Detected (Stopwatch / Call Start)*, or *Notification Timestamp*.
  * **Direction:** Count Up (Elapsed Stopwatch) or Count Down (Remaining Time).
  * Perfect for Discord voice calls, gaming sessions, and ongoing notifications that don't natively expose Android chronometers. The session time remains anchored and won't reset on notification updates.

* **Documentation & Asset Updates ([#467](https://github.com/D4vidDf/HyperBridge/pull/467)):**
  * Updated README with detailed sections for Phone and Adaptive Tablet / Foldable experiences.
  * Added refreshed high-resolution screenshots for Design Screen, Widget Studio, and Custom Translator split-view layouts.

* **Localization Updates:**
  * Updated translations across French, German, Hungarian, Indonesian, Italian, Korean, Polish, Portuguese, Spanish, Turkish, and Traditional Chinese.

---

### 🐛 Bug Fixes

* **Fixed Island Resizing on Media Counter ([#469](https://github.com/D4vidDf/HyperBridge/issues/469), [#470](https://github.com/D4vidDf/HyperBridge/pull/470)):**
  * Integrated Xiaomi HyperOS native `sameWidthDigitInfo` on Big Island for media playback counters.
  * Fixed visual jitter and constant island resizing caused by variable-width fonts when counting elapsed or remaining track duration.
  * SystemUI now updates the timer smoothly in native count-up/countdown mode while playing, and displays fixed-width monospaced digits when paused.

---

### What's Changed
* `docs: update README for 0.6.0 and refresh screenshots` by @D4vidDf in [#467](https://github.com/D4vidDf/HyperBridge/pull/467)
* `fix(translator): use sameWidthDigitInfo for media counter to prevent island resizing` by @D4vidDf in [#470](https://github.com/D4vidDf/HyperBridge/pull/470)
* `feat(translator): add configurable timer start mode and direction for custom translators` by @D4vidDf in [#471](https://github.com/D4vidDf/HyperBridge/pull/471)

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc3...v0.6.0-rc4

---

## HyperBridge v0.6.0-rc3 🚀 — Third Release Candidate

Welcome to the **third Release Candidate of HyperBridge 0.6.0**! 🚀

As we finalize the release of **0.6.0**, our focus remains squarely on polish, stability, and honoring default behaviors. This release candidate ensures that default built-in notification translators maintain their proven, classic layout while keeping powerful new pill customizations strictly scoped to custom dynamic translators.

---

### 🐛 Bug Fixes & Refinements

* **Restore Classic Pill Layout for Built-in Translators ([#465](https://github.com/D4vidDf/HyperBridge/issues/465))**: 
  - Restored the default compact pill design in `StandardTranslator` and `MessageTranslator` back to their exact **0.6.0-rc1** layout.
  - Granular slot configurations and right-side display modes (such as OTP extractions, boarding pass details, and custom media counter modes) are now scoped strictly to user-configured dynamic rules (`DynamicTranslator` and `CustomWidgetTranslator`).

---

### What's Changed

* fix(translator): restore standard and message translators to rc1 pill design by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/466
* chore(build): bump version to 0.6.0-rc3 by @D4vidDf

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc2...v0.6.0-rc3

---

## HyperBridge v0.6.0-rc2 🚀 — Second Release Candidate

Welcome to the **second Release Candidate of HyperBridge 0.6.0**! 🎉

As we approach the final stable release of **0.6.0**, our development focus remains strictly on **stabilization, bug fixing, and refining user experience**. This second release candidate addresses key community feedback from [#462](https://github.com/D4vidDf/HyperBridge/issues/462), bringing a complete revamp to compact pill customization, smart contextual extractions, and media playback counter modes.

---

### 🌟 What's New & Highlights

#### 💊 Complete Revamp of Pill Slot Customization
Take full control over what appears on both sides of the HyperOS island pill:
* **Left Slot Graphic Sources**: Choose between App Icon, Notification Icon, Sender Avatar, Media Album Art, Custom Theme Icon, or Hidden.
* **Left Slot Text Sources**: Choose between Notification Title, Message Body, Sender Name, App Name, Media Track Title, Media Artist, Custom Template (`{token}`), or None.
* **Categorized Right Slot Selector**: Organized into 4 clean sections in the editor:
  * 🧠 **Smart & Contextual**: Smart Auto-Detect, Verification OTP, Boarding Pass, Progress Percentage, Timer.
  * 💬 **Notification Content**: Notification Title, Message Body, Sender Name, Unread Message Counter.
  * 🎵 **Media & Playback**: Track Title, Artist Name, Media Counter.
  * 🎨 **Custom & Minimal**: Highlighted Text, Empty.

#### ⏱️ Media Playback Counter: Elapsed vs. Remaining Time
* Added the ability to choose your preferred **Media Counter Mode**:
  * **Time elapsed** (e.g. `02:45`)
  * **Time remaining** (e.g. `-01:15`)
* Added `{media.remaining}` variable token across custom micro-widgets, templates, and dynamic translators.
* Improved playback position extraction for streams, podcasts, and audio tracks with missing/zero duration metadata across Spotify, YouTube Music, Apple Music, and more.

#### ✈️ Smart Extractions for the Pill
* **Verification OTP / 2FA**: Automatically isolates 4–8 digit verification codes from incoming SMS and security notifications (`smart_action.OTP.code`).
* **Flight & Boarding Pass Details**: Extracts flight numbers (e.g. `IB3821`), gate assignments (e.g. `Gate B12`), seat numbers (e.g. `Seat 14A`), and boarding time.
* **Unread Chat Counter Badge**: Displays incoming or unread message count badges (`+3`).

---

### 🐛 Bug Fixes & Improvements

* **Fix Blank Right Pill Slot ([#462](https://github.com/D4vidDf/HyperBridge/issues/462))**: Corrected the HyperOS SystemUI text rendering type flag and empty title fallback that previously caused the right side of the pill to appear blank in standard templates.
* **Fix False "Incoming Call" State ([#462](https://github.com/D4vidDf/HyperBridge/issues/462))**: Decoupled the Call Kit template presentation from the active call engine so non-call notifications no longer trigger call timers or "Incoming call" labels.
* **Fix Missing Media Counter on Standard Translator**: Standard media notifications now properly resolve and display media counters instead of leaving the right slot empty.
* **Interactive Live Preview**: The compact pill preview in the Translator Editor now immediately reflects left icon/text sources, right slot choices, and elapsed vs. remaining counter modes.
* **Localization**: Full English and Spanish translations for all new pill slot settings and media counter options.

---

### What's Changed

* feat(translator): introduce granular pill slot customization, contextual right designs, and media counter modes by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/463
* chore(build): bump version to 0.6.0-rc2 by @D4vidDf

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-rc1...v0.6.0-rc2

---

## HyperBridge v0.6.0-rc1 🚀 — First Release Candidate

Welcome to the **first Release Candidate (RC1) of HyperBridge v0.6.0**! 🎉

> [!IMPORTANT]
> ### 🛑 Feature Freeze & Stabilization Phase
> With **v0.6.0-rc1**, HyperBridge officially enters its final development stage before the general 0.6.0 release.
> 
> Starting now, our main focus is on **fixing remaining issues, polishing edge cases, and ensuring overall performance and stability**. All new feature additions are paused for the 0.6.0 cycle and will land in future releases after 0.6.0 is out.
> 
> Please test this build and report any remaining issues on GitHub!

---

### 📱 Highlights: Redesigned for Tablets & Foldables

This release candidate introduces a major overhaul of the large-screen experience. Instead of simply stretching mobile phone layouts, HyperBridge now natively adapts to wide viewports, foldable postures, and landscape screens:

* **Adaptive UI Foundation**: Built on modern Window Size Class paradigms to ensure responsive, layout-aware rendering across tablets, foldables, and desktop/DeX modes ([#453](https://github.com/D4vidDf/HyperBridge/pull/453)).
* **Adaptive 3-Column Widget Studio**: Full advantage is now taken of wide displays by organizing design controls into an adaptive 3-column workspace featuring canvas panning and fluid viewport adjustments ([#456](https://github.com/D4vidDf/HyperBridge/pull/456)).
* **Split-Pane & Cascading Panes in Theme Creator**: Manage and edit themes without losing context. Inspect configurations on one side while adjusting color tokens, properties, and components on the other ([#455](https://github.com/D4vidDf/HyperBridge/pull/455)).
* **Adaptive Translator Experience**: The translation editor now features a dual-pane layout with cascading navigation, making string localization significantly faster and more intuitive on larger screens ([#460](https://github.com/D4vidDf/HyperBridge/pull/460)).

---

### 🎨 Widget Studio & Typography Overhaul

* **Custom Font Imports & Typeface Rendering**: Import your own TTF/OTF custom fonts directly into Widget Studio! Custom fonts are rendered to high-res bitmaps for widgets, button typefaces are fully customizable, and font resolution across notifications has been enhanced ([#446](https://github.com/D4vidDf/HyperBridge/pull/446), [#447](https://github.com/D4vidDf/HyperBridge/pull/447)).
* **Transparent Backgrounds & Container Color Overrides**: Gain finer control over visual hierarchy with per-container theme overrides and root canvas transparent background support ([#451](https://github.com/D4vidDf/HyperBridge/pull/451)).
* **Canvas Picture Backgrounds**: Set rich image backgrounds directly on the root canvas with improved notification visual fidelity ([#452](https://github.com/D4vidDf/HyperBridge/pull/452)).
* **Live Previews & Placeholders**: Customize preview placeholders, inspect live preview rendering in real time, and export designs directly with improved package bundling ([#457](https://github.com/D4vidDf/HyperBridge/pull/457)).
* **Direct Studio Design Creation**: Create custom designs directly via Widget Studio straight from the "Add Design" flow ([#449](https://github.com/D4vidDf/HyperBridge/pull/449)).
* **Refactored Image Selector**: Streamlined image source and configuration selection with the new `ImageConfigSelectorCard` component ([#458](https://github.com/D4vidDf/HyperBridge/pull/458)).

---

### 📦 Theme Management & `.hscheme` Packaging

* **New `.hscheme` Packaging Format**: Introduced the standardized `.hscheme` format with strict validation for dependable theme importing, exporting, and sharing ([#443](https://github.com/D4vidDf/HyperBridge/pull/443)).
* **Material 3 Expressive Theme Manager**: Redesigned Theme Manager utilizing Material 3 Expressive list items, smoother list animations, and human-friendly named file sharing ([#454](https://github.com/D4vidDf/HyperBridge/pull/454)).

---

### ⚡ Battery & Charging Improvements

* **Charging Speed Display & Dual-Cell Support**: Introduced a dedicated charging speed display mode, accurate wattage calculation for dual-cell batteries, and vendor-specific charge time estimation for Xiaomi/HyperOS devices ([#448](https://github.com/D4vidDf/HyperBridge/pull/448)).

---

### What's Changed
* feat(packaging): introduce .hscheme format and standardize package file validation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/443
* feat(studio): support custom font imports and revamp palette and font family pickers by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/446
* feat(widget): render custom fonts to bitmap, support button typefaces, and improve font resolution by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/447
* feat(charging): introduce charging speed display mode, dual-cell wattage support, and Xiaomi charge time estimation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/448
* feat(design): enable custom design creation via Widget Studio from add design flow by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/449
* feat(studio): add transparent background support and per-container color scheme overrides by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/451
* feat(widget): support picture backgrounds on root canvas and improve notification visual resolution by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/452
* feat: adaptive UI foundation for tablets, foldables, and landscape screens (Part 1) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/453
* feat(theme): modernize Theme Manager with Material 3 Expressive list items and named file sharing by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/454
* feat(theme): adaptive split-pane and cascading panes UI for Theme Creator on tablets and foldables by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/455
* feat(studio): introduce adaptive 3-column layout, canvas panning, and… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/456
* feat(studio): introduce preview placeholder customization, live preview rendering, and package bundling by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/457
* refactor(studio): extract ImageConfigSelectorCard for image source an… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/458
* feat(translator): introduce adaptive split-pane layout and cascading navigation in translator editor by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/460

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta5...v0.6.0-rc1

---

## HyperBridge v0.6.0-beta5 🚀

### 🌟 New: Community Showcase is Live!

We're excited to announce the launch of our new **[Official Community Showcase](https://hyper-bridge.app/showcase/)**! 

Users will soon be able to share their own custom creations directly with the community. To start off, **4 custom color schemes** are currently available to explore and download, with many more designs, templates, and presets rolling out over time.

> [!NOTE]
> The Showcase platform is brand new and in active development, so you might run into occasional rough edges or issues. If you notice any bugs or have suggestions, please feel free to report them on our [GitHub Issues](https://github.com/D4vidDf/HyperBridge-site/issues) or Discord!

---

### 🚀 Highlights & Features

- **⚡ Charging Island & Customization**: Added an interactive system Charging Status Island with customizable layout designs and real-time previews in settings (#424, #426).
- **🛠️ USB & Wireless Debugging Island**: Introduced an automatic island indicating active USB or wireless ADB debugging sessions (#430).
- **🔒 VPN Island Customization**: Full customization screen for the VPN Island, supporting multiple detection modes, provider priority sorting, and Cloudflare WARP adapter support (#431).
- **📱 Lock Screen Support for Custom Translators**: Added a "Show on lock screen" toggle in custom translator behavior settings. Dynamically manages `islandProperty` (0 while locked, 1 upon unlock) so islands display on the keyguard and dismiss/timeout properly once unlocked (#433).
- **🎨 Design & Translator Manager Overhaul**: Redesigned cards with clean overflow menus and delete confirmations, plus an upgraded share bottom sheet with static previews and export selectors (#428, #429).
- **🔗 Showcase Integration**: Featured banner cards in the app now link directly to their respective showcase pages (#427).
- **🧹 Island Architecture Cleanup**: Decoupled custom micro-widget bindings and source management from the permanent island (#432).

---

### What's Changed
* feat(system): charging status island by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/424
* feat(charging): add customizable layout design options and live preview for charging island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/426
* feat(design): link featured banner cards to showcase pages by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/427
* feat(design): redesign share bottom sheet with static previews, export selector, and optional linked translator by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/428
* feat(ui): redesign Design & Translator Manager cards with overflow menu and delete confirmation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/429
* feat(system): USB and wireless debugging island by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/430
* feat(vpn): introduce VPN Island customization screen, detection modes… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/431
* refactor(island): remove custom micro-widget binding and source management from permanent island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/432
* feat(translator): add show on lock screen behavior override and dynamic property switching by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/433

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta4...v0.6.0-beta5

---

## HyperBridge v0.6.0-beta4 🚀

Welcome to **v0.6.0-beta4**! This release introduces the all-new **Studio Design** & Spatial Island Builder, completing our initial development roadmap for 0.6.0 ([#268](https://github.com/D4vidDf/HyperBridge/issues/268)), alongside translator persistence, navigation state preservation, and critical fixes for messaging, calls, and progress tracking.

---

### 🎨 Spotlight: Studio Design & Micro-Widgets

With Beta 4, HyperBridge evolves beyond fixed notification layouts. The new **Design Hub & Studio Design** empowers you to visually construct, style, and bind completely custom micro-widgets that render directly inside your Dynamic Island as rich native views.

#### 🧱 Building Blocks: The Hierarchical Node System
The Studio features a layer-based tree editor inspired by KWGT and modern UI builders. You can arrange, nest, lock, and style a wide variety of specialized **Node Types**:

* **Layout Containers (`Row`, `Column`, `Box`):**  
  Structure complex layouts with responsive spacing, alignments, and nesting. Group elements together to build balanced, multi-column or stacked widget cards.
* **Text Nodes:**  
  Display static labels or bind dynamic notification tokens (e.g., `{notif.title}`, `{notif.text}`, `{device.battery}`). Includes full control over typography, font families, sizing modes (fixed, fit-width, fit-box), auto-scrolling marquee for long titles, drop shadows, and blend modes.
* **Button Nodes:**  
  Turn your island into an interactive control center. Buttons can trigger:
  * **Notification Actions:** Trigger action buttons directly from the notification (e.g., Archive, Mark as Read, Accept).
  * **Interactive Triggers:** Quick inline reply, app launching, or custom deep links.
  * **Smart Actions:** One-tap OTP copying, map navigation, or web shortcuts.
  * **Media Controls:** Play/pause, next, and previous track controls.
  * **Styling & Overrides:** Customize shapes (rounded rect, pill, circle, squircle), icons, sub-icons, borders, and set **conditional state overrides** (e.g., automatically swap between Play and Pause icons when media state changes).
* **Image Nodes:**  
  Display notification large icons, app icons, media album artwork, or custom imported assets with border radii and color tinting options.
* **Progress Nodes:**  
  Visualize live progress (downloads, timers, media playback, battery level) with configurable tracks, linear fills, multi-color gradient thresholds, and optional thumb indicators.
* **Shape Nodes:**  
  Add backgrounds, dividing lines, accent pills, and decorative containers with custom corner radiuses, strokes, and solid/gradient fills.

#### 🏝️ Powering Custom Views on the Island
* **Native Island Rendering:**  
  Your custom widget documents are compiled directly into native Android views (`RemoteViews`) and presented dynamically within the HyperIsland overlay.
* **Spatial Size Adaptation:**  
  Design and preview custom layouts across all island configurations: **Small**, **Medium**, **Large**, **Extra-Large**, and **Snapshot**.
* **Conditional Visibility (`showIf`):**  
  Nodes can react intelligently to notification payload data. You can set rules to display certain nodes only when specific conditions are met (e.g., *"only show this button if the notification has an inline reply"*, *"only show progress when a download is active"*, or *"hide icon if empty"*).
* **Live Scenario Switcher:**  
  Preview and stress-test your design right inside the Studio against simulated real-world scenarios—including live audio playback, OTP messages, active downloads, and incoming calls.
* **Translator Integration & Persistence:**  
  Pair your custom widget documents with custom notification translators, configure compact pill media ordering, and save or duplicate designs with decoupled assets.
* **Shareable Import / Export & Full Backups:**  
  Import and export designs via `.hwidget` files, complete with file-association import modals and full system backup support.

📖 **Learn More & Read the Guide:**  
Find detailed walkthroughs, variable cheat sheets, and tutorials in the official documentation:  
👉 **[Custom Widget Studio Documentation](https://hyper-bridge.app/docs/customization/custom-widget-studio/)**

> ⚠️ **Early Development & Roadmap Notice:**  
> This milestone completes the initial feature development roadmap for **HyperBridge 0.6.0** ([#268](https://github.com/D4vidDf/HyperBridge/issues/268)). However, **Studio Design is in an early development phase**—minor errors, layout quirks, and unexpected scenarios may still occur.  
> Completing the initial roadmap does **not** mean 0.6.0 is ready for stable release yet. We are entering an extensive testing and refinement phase to address edge cases, optimize performance, and fine-tune customization across various device form factors.

---

### 🚀 Translator & Notification Enhancements
- **Custom Widget Island Styling:** Translators can now bind directly to custom widget documents and adjust compact pill media ordering per application.
- **Float Only on First Alert:** Added a dedicated toggle in translator settings to suppress repeated heads-up pop-ups when notifications frequently refresh their progress or contents.
- **AndroidX MessagingStyle Avatars:** Full support for `MessagingStyle` contact profile avatars on messaging islands, fixing an issue where user avatar pictures were incorrectly tinted with system theme colors.
- **Whole-Word Call Matching:** Refined call keyword classification so mute and unmute keywords are matched strictly as whole words, avoiding false-positive triggers on similar text.
- **Discount Keyword Progress Filter:** Added keyword filtering to prevent e-commerce promotional discount percentages from being falsely categorized as active download progress.

---

### 🛠️ Fixes & Improvements
- **Navigation & Screen State Retention:** Fixed an issue where rotating the device or switching between Light and Dark mode would wipe the navigation backstack and kick the user back to the Home Active apps tab. The navigation stack, current screen, and active tab (`Active`, `Library`, `Design`) are now properly preserved across configuration changes.
- **Material 3 & Dependency Updates:** Updated core SDK versions, dependencies, and Material 3 theme configurations for improved system compatibility and smoother UI rendering.

---

### What's Changed
* fix(messaging): support AndroidX MessagingStyle avatars and prevent photo tinting (#395) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/406
* PR: KWGT-Style Micro-Widgets Studio & Spatial Island Builder (#273, Phase 5) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/411
* fix(call): match mute/unmute keywords as whole words by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/408
* feat: custom design translator persistence, file association import modals, and full backup support for translators/designs by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/413
* fix: decouple widget ID and assets when duplicating a custom design by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/414
* feat(translator): customizable compact pill media order and custom widget island styling by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/415
* feat(translator): add 'float only on first alert' toggle to suppress repeated heads-up pop-ups on updates by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/416
* chore: update SDK versions, dependencies, and Material 3 theme configuration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/418
* fix(progress): a discount percentage is not download progress (#408 follow-up) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/412
* feat(studio): update button shape selector options and add shape serialization test by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/419
* fix(nav): preserve navigation stack and home screen tab across configuration changes by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/420

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta3...v0.6.0-beta4

---

## HyperBridge v0.6.0-beta3 🚀

Welcome to **v0.6.0-beta3**! This release introduces the all-new **Design Hub** with a Bento Grid layout, a visual **Island Template Composer** supporting all 10 official Xiaomi HyperOS island layouts, critical fixes for Xiaomi HyperOS 4 Beta compatibility, and a streamlined documentation section.

---

### 🎨 Visual Island Template Composer & New Design Hub
- **Redesigned Design Screen:** A modern Bento Grid interface that puts Themes, Island Widgets, Custom Designs, and Smart Translators at your fingertips.
- **10 Official HyperOS Island Templates:** Compose rich Dynamic Island layouts directly within the app using official templates—ranging from delivery tracking, boarding passes, progress transfers, and call cards to media capsules.
- **Visual Design Manager:** Easily filter, inspect, preview, and toggle active custom designs per app or system-wide.
- 📖 **Learn more in the docs:**
  - [Customization Overview](https://hyper-bridge.app/docs/customization/)
  - [Design Hub Guide](https://hyper-bridge.app/docs/customization/design-hub/)
  - [Custom Designs & Templates](https://hyper-bridge.app/docs/customization/custom-designs/)
  - [Theme Creator](https://hyper-bridge.app/docs/customization/theme-creator/)
  - [Widgets Guide](https://hyper-bridge.app/docs/customization/widgets-guide/)

> ⚠️ **Note on the Featured Section:**  
> The **Featured** section on the Design screen is currently a work in progress (preview placeholders). In the stable **HyperBridge 0.6.0** final release, this carousel will directly connect to the official website and community hub, allowing users to discover, browse, download, and install community themes, custom designs, and smart translators with a single tap.

---

### 🚀 Streamlined Guides & Direct Documentation Access
- In-app help sheets and guide links have been consolidated into clean, direct section cards pointing straight to official, up-to-date online guides:
  - 🎨 **[Customization](https://hyper-bridge.app/docs/customization/):** Themes, templates, custom translators, and island widgets.
  - ⚡ **[Features](https://hyper-bridge.app/docs/features/):** System apps integration (Timer, Recorder, Screen Recording), Smart Actions, Inline Reply, and Permanent Island.
  - 🛠️ **[Advanced](https://hyper-bridge.app/docs/advanced/):** Shizuku override, troubleshooting, diagnostics, and power-user configurations.
  - 🧩 **[Custom Translators Specification](https://hyper-bridge.app/docs/customization/custom-translators/):** Build regex and condition-based interceptors for any notification.

---

### 🛠️ Fixes & Improvements
- **HyperOS 4 Beta Compatibility:** Fixed an issue where standard and messaging notification islands were skipped by the system on HyperOS 4 Beta by ensuring the `dismissible` island parameter is explicitly set to `false`.
- **Direct App Launching from Messaging Islands:** Tapping on message island capsules now opens the target application reliably via a direct activity intent rather than an intermediate broadcast trampoline.
- **String Quota & Performance Optimization:** Massive reduction and deduplication of app string resources to keep Crowdin hosted translations within limits, while keeping guides richer and always current on the website.

---

### What's Changed
* fix: message island tap opens the app through an activity, not a broadcast trampoline (#371, #382) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/386
* fix: ensure small and big island visibility on HyperOS 4 Beta by setting dismissible to false by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/393
* feat(design): Visual Island Template Composer with 10 official HyperOS templates, Design Hub Bento Grid & Design Manager (#272, #327, #383, #385) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/390
* refactor(strings): optimize string resources for Crowdin quota and streamline documentation guides by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/399

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-beta2...v0.6.0-beta3

---
## HyperBridge v0.6.0-beta1 🚀

Welcome to **HyperBridge v0.6.0-beta1**! This milestone release marks the arrival of the all-new **Custom Translators Framework (`.htrans`)**, powerful **RAW_PARAM_V2 presentation modes**, built-in **Visual Translator Editor**, **System Update Islands**, and key stability fixes for Android 15 & 16.

---

{{< alert icon="triangle-exclamation" >}}
### ⚠️ Beta Notice: Custom Translators & Full Engine Rework
This release includes a **complete architectural rework of our translation engine** and the very first public implementation of the Custom Translators system. 

Because this is a major transition:
- Some advanced features, custom edge-case layouts, or specific token interpolations may still behave unexpectedly or contain bugs.
- Certain legacy behaviors or templates may require minor adjustments.

**We need your feedback!** If you encounter any bugs, crashes, broken presentations, or missing features, please let us know by [opening a GitHub Issue](https://github.com/D4vidDf/HyperBridge/issues/new/choose) or posting in our [Discussions](https://github.com/D4vidDf/HyperBridge/discussions). Your reports directly help us stabilize the engine for the final 0.6.0 release.
{{< /alert >}}

---

### 🌟 Highlights & Major Features

#### 🧩 Custom Translators Framework (`.htrans`)
Take total control over how any app's notifications render on Xiaomi HyperOS Super Island. Define custom matching rules, regex extractions, variable tokens, dynamic actions, and theme bindings without waiting for app updates.
- **Import, Export & Share**: Seamlessly package `.htrans` or `.htrans.zip` packages with embedded artwork and share them across devices via Storage Access Framework (SAF).
- **Built-in Visual Editor**: Build and test translators directly inside the HyperBridge app.

📖 **Learn more in our documentation:**
- [Custom Translators Overview](https://hyper-bridge.app/docs/customization/custom-translators/)
- [Translators Specification & Schema Reference](https://hyper-bridge.app/docs/advanced/translators-specification/)
- [Theme Creator & Bundling Guide](https://hyper-bridge.app/docs/customization/theme-creator/)

---

#### ⚡ Advanced Custom Translations: `RAW_PARAM_V2` Mode
For advanced creators, the new `RAW_PARAM_V2` presentation mode lets you bypass standard layout constraints and write pure HyperOS Super Island JSON contracts with dynamic token interpolation (`{notif.title}`, `{media.artist}`, `{var.custom}`, `{pic.key}`).
- **Dynamic Elements**: Full support for `coverInfo`, `progressInfo`, `chatInfo`, `baseInfo`, and `bgInfo` (color & picture background).
- **Dual Island Layouts**: Full custom configurations for both `smallIslandArea` and `bigIslandArea` (`imageTextInfoLeft` / `imageTextInfoRight`).
- **Dynamic Variables & Actions**: Extract progress percentages, live timestamps (`startText`/`endText`), and map custom intents or smart actions on the fly.

🔗 **Official Xiaomi Specifications & Guides:**
- [Official Xiaomi HyperOS Focus Notification & Island Parameters Guide](https://dev.mi.com/xiaomihyperos/documentation/detail?pId=2131)
- [Official Xiaomi Super Island Template Library Specification (PDF)](https://mag-admin.cnbj1.mi-fds.com/mag-admin/island/%E5%B0%8F%E7%B1%B3%E8%B6%85%E7%BA%A7%E5%B2%9B%E6%A8%A1%E6%9D%BF%E5%BA%9320260129.pdf?GalaxyAccessKeyId=5151729087601&Expires=9223372036854775807&Signature=BAXCOHXbEjDgaKSfEnU3UScw4KQ%3D)

---

#### 🔄 System Update Island Integration
HyperBridge now brings a native-like experience to Xiaomi System Updates:
- Track download and install progress directly on the Super Island.
- Dedicated customization and timeout settings within the app.

---

### 🐛 Fixes & Improvements

- **Android 15+ Message Interaction**: Fixed an issue where tapping a messaging island did not open the target application.
- **Android 16+ Island Grouping**: Fixed force-grouping behavior so bridged islands are only grouped where Android 16+ grouping APIs exist.
- **Summary Island Clean-up**: Fixed an issue where the island group summary lingered after all individual islands were dismissed.
- **CI / Quality Gating**: Added GitHub Actions workflow for automated PR test verification and APK artifact generation.

---

### 📋 What's Changed

* ci: add GitHub Actions workflow for PR test gating and debug APK artifact (#349) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/352
* feat: add system update island integration and customization settings by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/365
* fix: only group bridged islands on Android 16+, where force grouping exists (#358) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/368
* feat(translators): Custom Translators Framework (.htrans), Visual Editor, Dynamic Engine, Theme Bundling & SAF Sharing (#271) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/353
* feat: add RAW_PARAM_V2 presentation mode with custom variables and actions by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/369
* fix: message island tap opens the app again on Android 15+ (#359) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/366
* fix: drop the island group summary once no island is left (#372) by @noelpatata in https://github.com/D4vidDf/HyperBridge/pull/373

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-dev4...v0.6.0-beta1

---

## HyperBridge v0.6.0-dev2 🚀

Hyper Bridge **v0.6.0-dev2** is the second development release of the v0.6.0 cycle!

This milestone introduces contextual **Smart Action Buttons** (one-tap OTP copy, URL opening, dialing, parcel tracking, and directions), resolves critical permanent island yielding and auto-hide TTL behaviors, enhances the real-time **Diagnostics engine**, overhauls settings navigation and M3 Expressive UI layouts, repairs multi-language character encodings, and brings a redesigned **Featured Notification Warning Banner**.

---

### ⚡ Context-Aware Smart Action Buttons

* **One-Tap OTP Copy**: Automatically detects one-time passwords and SMS verification codes from incoming message notifications and renders a dedicated copy button directly on the island.
* **Open Links & Dial Numbers**: Intelligent pattern detection extracts URLs and telephone numbers from notification bodies, letting you open links or start phone calls with a single tap.
* **Track Parcels**: Automatically recognizes carrier package tracking numbers and enables instant shipment lookups.
* **Turn-by-Turn Directions**: Identifies shared map links (Google Maps, etc.) and street addresses in message text, offering an immediate **Directions** action button.
* **M3 Expressive App Exclusion Picker**: Choose exactly which apps should or shouldn't generate Smart Actions via a redesigned Material 3 Expressive bottom sheet with instant search and filter controls.

#### ⚙️ How to Enable Smart Actions
* **Globally**: Navigate to **Settings** → **Global Settings** → toggle **Smart Actions** on.
* **Per-App**: Open any application in the app list (Active Apps or Library) → **Island Behavior** → customize or override Smart Action buttons specifically for that app.

---

### 🏝️ Island Lifecycle & Timing Fixes

* **Permanent Island Yielding Overhaul**: Fixed an issue where the Permanent Island remained hidden indefinitely behind long-lived native focus or media notifications ([#255](https://github.com/D4vidDf/HyperBridge/issues/255)). It now yields to native islands only momentarily on new events before gracefully restoring.
* **Accurate Auto-Hide TTL**: Message and standard islands now strictly honor the user-configured Auto-Hide timeout (TTL) ([#278](https://github.com/D4vidDf/HyperBridge/issues/278)), ensuring stale islands dismiss reliably and never remain stuck on screen.

---

### 🩺 Enhanced Diagnostics & Observability

* **Silent Drop Tracking**: The Diagnostics event feed now records silent drops along with exact classification reasons (e.g. blocked keywords, DND, group summaries, or rate limits).
* **System Removals & Spawns**: Real-time event auditing for island additions, updates, and dismissals, giving users and developers clear transparency into notification pipeline decisions.

---

### 🎨 Settings Refinement & Material 3 Expressive UI

* **Streamlined Settings Hierarchy**: Global Settings is now front-and-center as the primary entry point, with descriptive subtitles outlining island behavior, engine selection, inline replies, and smart actions.
* **Guides & Help Reorganization**: Moved system setup and permission walkthroughs into a consolidated "Guides and help" section for cleaner navigation.
* **Redesigned Featured Notification Banner**: Replaced intrusive dialogs/banners with an expressive `FeaturedNotificationWarningBanner` located cleanly beneath the top app bar exclusively on the Active Apps page, complete with an expandable detail dialog.
* **Consistent Component Padding**: Standardized card margins, toggle alignments, and content-to-action spacing across all configuration subscreens.

---

### 🌍 Translations & Encoding Repairs

* **Mojibake / Character Encoding Repair**: Fixed corrupted special characters across community translations (Russian, Ukrainian, Polish, French, Hungarian, Indonesian, etc.) ([#309](https://github.com/D4vidDf/HyperBridge/issues/309)) and integrated automated sanitization tooling.
* **Spanish Localizations & Credits**: Added full Spanish translations (`values-es-rES` and `values-es-rEM`) for call stages and new settings strings, alongside community credits for System Islands & Enhancements.

---

### What's Changed
* feat: Smart Action buttons — OTP copy, open link, dial, track parcel (#270, Phase 2) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/303
* fix: permanent island no longer stays hidden behind long-lived media/focus notifications (#255) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/304
* feat(diagnostics): record silent drops, new islands and system removals by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/308
* fix(i18n): restore broken special characters across translations and preserve community updates (#309) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/311
* fix: island TTL for message/standard islands now follows Auto-hide (#278) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/312
* update dev branch by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/313
* feat(settings): add System Islands & Enhancements credit and update Spanish localizations by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/314
* refactor(ui): overhaul settings screens layout, navigation customization, and smart action app picker by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/315
* feat(ui): introduce `FeaturedNotificationWarningBanner` and move warning UI to `ActiveAppsPage` by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/317
* feat(smart-actions): Directions button for shared map links (#270) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/316
* feat(smart-actions): Directions button for street addresses (#270) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/318

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.6.0-dev1...v0.6.0-dev2

---

## HyperBridge v0.6.0-dev1 🚀

Hyper Bridge **v0.6.0-dev1** is the first development release of the v0.6.0 cycle! 

This release introduces native system islands for Screen Recording and VPN, overhauls the core notification lifecycle for zero-latency performance, integrates messaging deduplication and call state machines, adds step-by-step floating notification setup guidance, connects to the new web documentation & changelog platform, brings brand-new dedicated **Diagnostics** and **Bug Report** screens, and completely redesigns the per-app configuration experience with dedicated subscreens and integrated Island Widget management.

---

### 📱 Redesigned App Configuration Screen & Subscreens

* **Full-Screen Workspace Migration**: Migrated away from cramped modal bottom sheets on the Active Apps and Library tabs to a dedicated full-screen `AppConfigScreen` with complete gesture and hardware back-stack support.
* **Expressive Card Grouping**: Replaced cluttered inline accordion dropdowns with 3 distinct connected card groups using variable-corner shapes inspired by the Theme Creator:
  1. *Core Behavior & Filters* (Active Notification Types, Island Behavior, Blocked Terms).
  2. *Island Widgets* (Per-app widget management).
  3. *Future Extensions* (Custom Design & Custom Translators with prominent **"COMING SOON"** badges).
* **Dedicated Subscreen Navigation**: Smooth horizontal animated transitions into dedicated subscreen containers (`SubscreenScaffold`), complete with tonal back buttons matching the `InfoScreen` design.
* **Streamlined Island Behavior**: "Use Global Defaults" is now the top-level option; tweaking any slider or toggle seamlessly converts settings into custom overrides, while re-enabling global defaults instantly clears overrides back to defaults.
* **Blocked Terms Vertical List**: Blocked keywords are now organized in clean, separate containers featuring an input box card on top and an expressive vertical list below with one-tap removal.
* **Future Extension Previews**: Added dedicated placeholder subscreens for upcoming community Custom Designs and Custom Translators with direct links to track progress on GitHub.

---

### 🧩 Unified Island Widgets Management

* **Reusable App-Filtered Widget Picker**: Clicking "Add Widget" in the app configuration screen opens the unified `WidgetPickerScreen` automatically filtered to providers from that specific application, auto-expanding its widget list and adapting the title to "Select Widget".
* **Live Configuration & Editing**: Selecting any widget immediately transitions into `WidgetConfigScreen` to configure custom sizes, render modes, timeouts, and shade overlays. Configured widgets in the app list can also be tapped directly or edited via an edit icon button.
* **Adaptive Live Previews**: Widget previews in the list dynamically scale their container height to match the configured `WidgetSize` (`SMALL`, `MEDIUM`, `LARGE`, `XLARGE`, `ORIGINAL`), with proper measure and layout constraints for crisp rendering.
* **Floating Action Button**: Moved the "Add Widget" trigger to a prominent `FloatingActionButton` with comfortable bottom scroll padding.

---

### 🌐 New Documentation Website & Offloaded Changelogs
* **Dedicated Docs Platform**: We have launched our official documentation website! Complete changelogs, setup guides, and technical explanations have moved to the web to keep the app lightweight and documentation easily searchable.
* **Direct In-App Navigation**: The Info screen now links directly to the online documentation and release notes, ensuring you always have access to the latest guides and version history.

---

### 🔍 New Diagnostics & Bug Report Screens

#### 🩺 Real-Time Diagnostics Screen
* **Subsystem Health Checks**: Live status indicators for Notification Listener Service connection, `POST_NOTIFICATIONS` permission, HyperOS Island hardware support, and Featured Notification permissions.
* **Live System Metrics**: Instant visibility into active island counts, active widget tracking, and selected allowed apps.
* **Rolling Sanitized Event Log**: An in-app diagnostic log viewer showing recent notification events and translation statuses in real-time, making it effortless to see why a particular notification did or didn't become an island.
* **Material 3 Expressive Design**: Clean card-based layout with full Compose preview support for faster development and inspection.

#### 🐛 Streamlined Bug Report Screen
* **Automated System Profiling**: Gathers device model, Android version, HyperOS build, active settings, and bridge status automatically.
* **Privacy-Sanitized Exports**: Sensitive text, notification content, and personal information are automatically scrubbed and redacted.
* **One-Tap GitHub Ready Formatting**: Formats your issue into a structured, clean Markdown template and copies it directly to your clipboard so you can paste it straight into GitHub Issues.

---

### 🚀 Key Highlights & New System Islands

#### 🎥 Native Xiaomi Screen Recording System Island
* **Live Recording Ticker**: Dynamic island ticker displaying active recording duration in real time.
* **Direct IPC Controls**: Full interaction with Xiaomi’s screen recorder service (`com.miui.screenrecorder`) via IPC to pause, resume, and stop recordings directly from the island.
* **Saved Completion Banner**: Quick-access summary and preview banner with action handlers when a screen recording finishes saving.
* **Dedicated Settings**: Custom configuration screen to adjust screen recording island behavior.

#### 🛡️ VPN Connectivity & System Island
* **System-Level Observer**: Monitors VPN network capabilities (`TRANSPORT_VPN`) natively without needing root or Shizuku.
* **Known Provider Adapters**: Out-of-the-box support for popular VPN providers (WireGuard, OpenVPN, Cloudflare 1.1.1.1 WARP, ProtonVPN, Tailscale, Mullvad, and more).
* **Active Status & Disconnect**: Displays live connected duration, country flag resolution, and offers a one-tap disconnect button right from the island.
* **System Integrations Tab**: Conveniently manage VPN and system island toggles separate from regular apps.

---

### ⚡ Performance & Core Lifecycle Overhaul

* **Zero-Latency In-Memory Dispatch**: Moved preference lookups on the hot notification path to cached in-memory state flows, eliminating SQLite/DataStore I/O bottlenecks.
* **Generation Gating (`SourceProcessingGeneration`)**: Automatically supersedes outdated translation jobs during rapid notification updates.
* **Expiry Registry (`ExpiredIslandRegistry`)**: Tracks expired notification state to eliminate ghost islands, resurrecting dismissed notifications, and visual flicker.
* **`IslandUpdateResolver`**: Reconciles incoming changes against existing active islands, updating state smoothly in-place.

---

### 💬 Messaging & Call Enhancements

* **Presentation Family Tracking**: Correlates group summaries and per-conversation child notifications across apps like WhatsApp, Telegram, and Signal.
* **Fingerprint Deduplication**: Identifies and suppresses duplicate notification popups during rapid message bursts ("chat storms").
* **Call Lifecycle State Machine**: Classifies and manages Incoming, Ongoing, Held, and Ending call states with dedicated microphone live/muted indicators.

---

### 🎨 UI & Setup Guidance

* **Floating Notification Setup**: Step-by-step guidance to disable Xiaomi's native floating heads-up notifications per app to avoid visual duplication over islands.
* **System Integrations Section**: Separates built-in system modules (Screen Recording, VPN) from standard third-party apps for clearer management.

---

### 🛠️ Stability & Framework Fixes

* **SecurityException Guard**: Safely guarded calls to `NotificationListenerService.activeNotifications` before the listener service connects or after disconnection.
* **Safe Intent Dispatch**: Guarded against null or canceled `PendingIntent` executions.
* **Unit Test Coverage**: Comprehensive suite of **243 passing unit tests** covering all reducers, trackers, and translation policies.

---

### 💖 Community & Credits
Special thanks to **[Sykeptical](https://github.com/sykeptical)** for their foundational contributions to Screen Recording controls, messaging deduplication, call state handling, and VPN integration originally developed in their fork and integrated into HyperBridge v0.6.0.

---

### What's Changed
* l10n: Update Korean translation by @alexkoala in https://github.com/D4vidDf/HyperBridge/pull/276
* feat(i18n): add comprehensive Arabic language translation by @solom185 in https://github.com/D4vidDf/HyperBridge/pull/280
* chore: bump version to 0.6.0-dev1 and migrate changelogs to web docum… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/281
* Epic/283 epic port integrate features and enhancements from sykeptical fork into hyper bridge v060 by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/300
* Feature/app config screen by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/301

### New Contributors
* @solom185 made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/280

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.7...v0.6.0-dev1

---

## v0.5.7: Performance & Sync Update

This release focuses on significant under-the-hood performance improvements and stability fixes. **Version 0.5.7 marks the final minor update for the 0.5.x branch**, as Hyper Bridge officially begins the development of the next major milestone: **v0.6.0**.

### ⚡ Performance & R8 Optimizations
*   **App Optimization Enabled:** Enabled full R8 code shrinking, obfuscation, and resource shrinking. This results in a significantly smaller APK size and improved runtime performance by removing unused code and optimizing class loading.
*   **Build System Upgrade:** Upgraded to **Android Gradle Plugin 9.3.2** and **Gradle 9.5.0** to leverage the latest stability and build-time optimizations.

### 🛠️ Bug Fixes & Stability
*   **Duplicate Prevention:** Improved the logic for messaging apps (like WhatsApp/Telegram). The service now intelligently skips group summaries that would otherwise create redundant islands when live conversations are already active (Fixes #258 — Thanks @noelpatata2!).
*   **Sync Reliability:** Refined the notification synchronization engine to prevent original system notifications from being prematurely dismissed.

### 🌐 Localization
*   Added **Japanese** translation (Thanks @gyuhowa1122-glitch!).
*   Updated Spanish and Portuguese (BR) strings.

### 🤝 Acknowledgements
*   Added a **Special Thanks** section in the app settings acknowledging **Stardawn** for their research on the XMSF workaround that enables HyperIslands on Chinese ROMs.

---

### What's Changed
* Add Japanese translation by @gyuhowa1122-glitch in https://github.com/D4vidDf/HyperBridge/pull/253
* fix: skip group summaries that duplicate live conversation notifications by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/258

### New Contributors
* @gyuhowa1122-glitch made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/253

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.6...v0.5.7

---

## v0.5.6: Landscape Hide & Stability Fixes

### What's Changed
* fix: validate highlightColor before passing to SystemUI by @Wangtaotaoo in https://github.com/D4vidDf/HyperBridge/pull/248
* fix: permanent island disappearing after notifications/unlock (#237) by @noelpatata2 in https://github.com/D4vidDf/HyperBridge/pull/243
* feat: Add option to hide Permanent Island in landscape orientation by @ansjdev in https://github.com/D4vidDf/HyperBridge/pull/235

### New Contributors
* @noelpatata2 made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/243
* @ansjdev made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/235

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.5...v0.5.6

---

## v0.5.5: Messaging & Update Fixes

This release focuses on significantly improving how islands handle notifications, squashing bugs related to Live Updates, and overhauling messaging grouping so your experience feels smoother and less cluttered.

### ✨ Features & Improvements
* **Messaging Grouping Overhaul:** Completely reworked how messaging-style notifications (like WhatsApp) are grouped to prevent duplicate islands from spawning. (#217)
* **Permanent Island Upgrades:** Improved the stability and logic for permanent/sticky islands to ensure they display and behave correctly. (#222)
* **Live Update Inline Replies:** You can now use the inline reply editor directly from Android 16 Live Update notifications. (#224)

### 🐛 Bug Fixes
* **Notification Drop & Discard Logic:** Fixed a critical issue where islands were not being properly removed when dismissed, and prevented random notification drops. (#221)
* **Live Update Icons:** Fixed a bug where the original application icon wouldn't display properly inside the Live Update builder. (#224)

### 🧹 Maintenance & Chores
* **Cleaned Up Localization:** Safely removed 98 unused strings from the project without breaking UTF-8 encoding, resolving broken characters in localized strings. (#219)

---

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.4...v0.5.5

---

## v0.5.4: Critical Bug Fix

### What's Changed
* fix: NLS reliability, Safe Mode crash loop, and implement auto-migration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/216
* fix: Clamp progress percent to [0, 100] to prevent SystemUI crash by @Wangtaotaoo in https://github.com/D4vidDf/HyperBridge/pull/214

### New Contributors
* @Wangtaotaoo made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/214

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.3...v0.5.4

---

## v0.5.3: Stability & Crash Fixes

This release focuses on improving stability and fixing several major crashes reported in production.

### 🛠️ Bug Fixes
- **App Startup Stability**: Fixed a critical double-checked locking bug in the internal database connection that caused `SQLiteCantOpenDatabaseException` and exhausted file descriptors during warm starts.
- **Theme Creator Reliability**: Fixed a `ConcurrentModificationException` when saving themes by ensuring thread-safe map copying during background generation.
- **MIUI Compatibility**: Bypassed aggressive MIUI theme engine hooks that intercepted the standard launcher icon in the onboarding flow, causing an instant `OutOfMemoryError` (`RecordingCanvas.throwIfCannotDraw`) on Xiaomi devices.
- **Backup Resilience**: Improved the JSON backup parser to catch and handle `Throwable` (including `OutOfMemoryError`), allowing the app to gracefully reject corrupted or oversized backups without crashing.
- **Predictive Back**: Mitigated rare `WindowOnBackInvokedDispatcher` null pointer exceptions related to Jetpack Compose gestures.

---
**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.2...v0.5.3

---

## v0.5.2: Inline Reply, Performance & Stability

This release brings a brand new inline reply experience, allowing you to respond directly from the island, along with major performance optimizations and crash fixes.

### ✨ New Features & Improvements
- **Inline Reply Overlay**: Implement a brand new Inline Reply overlay! Reply to messages directly from the island without opening the app.
- **Inline Reply Customization**: Fully customize the look of the new inline reply editor globally or per-app via the new Global Settings -> Inline reply section.
- **Service Memory Overhaul**: Overhauled NotificationListener memory architecture to use an in-memory ConcurrentHashMap, dropping background CPU overhead and database reads to 0%.
- **Warm Start Performance**: Deferred `AppDatabase` allocation and moved `getPackageInfo` requests off the main UI thread, vastly improving warm start performance on ARM Cortex-A75 / Mali G52 architectures.

### 🐛 Bug Fixes
- **Theme Creator Crash**: Migrated to `ConcurrentHashMap` to resolve `ConcurrentModificationException` during theme asset generation.
- **WelcomePage ANR**: Replaced synchronous `PackageManager` operations with standard `painterResource` to prevent `WelcomePage` ANR (Input Timeout).
- **Widget Picker OOM**: Offloaded `toBitmap` scaling to `Dispatchers.IO` and enforced dimension coercions to eliminate `RecordingCanvas.throwIfCannotDraw` constraints and OOM crashes.
- **UI Layout Exceptions**: Replaced rigid `.heightIn(min = XX.dp)` with `.defaultMinSize(minHeight = XX.dp)` globally to prevent Jetpack Compose Layout Constraint Exceptions on smaller screens.
- **Backup Errors**: Re-routed `Gson` to consume native `InputStreamReader` streams, dramatically reducing heap usage and preventing `OutOfMemoryError` on large JSON backups.

---
### What's Changed
* Fix/system UI crash by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/204
* perf: optimize Notification Listener via synchronous memory caching by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/206
* feat: implement Inline Reply overlay and theme customization by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/207

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.1...v0.5.2

---

## v0.5.1: Fixes & Refinements

This release focuses on major bug fixes regarding notification stability, quality-of-life improvements, and permission handling for Xiaomi devices.

### 🐛 Bug Fixes
- **WhatsApp Duplicates Fixed**: Resolved an issue that caused duplicate WhatsApp notifications to appear.
- **Notification Flicker & Crashes Fixed**: Fixed a crash caused by receiving multiple notifications in a short timeframe. Previously, the app would cancel and recreate notifications upon updates; it now safely updates notifications normally, completely eliminating the notification flicker and improving stability.
- **Notification Intents Restored**: Fixed an issue where clicking a featured notification would incorrectly route to the troubleshooting screen instead of the original app (e.g., Spotify, WhatsApp). Notifications now route correctly when permissions are granted!
- **Settings UI Polish**: Restored the missing rounded corners on the "Permanent Island" option in the Global Settings list for a cleaner aesthetic.
- **Improved Fallback Notifications**: If HyperBridge detects that the system cannot render a Featured Notification, it falls back to a standard Android notification. Clicking the fallback notification or its "Troubleshoot" action button now directly opens the Troubleshooting guide.

### ✨ New Features & Improvements
- **Remove Island on Dismiss**: Added a new option to automatically remove the island if the original system notification is dismissed.
- **Featured Notifications Diagnostics**: Added a new check screen during Onboarding to verify if your Xiaomi device supports Featured Notifications and if the required system permissions are enabled.
- **Setup Health Integration**: The "Featured Notifications" permission status is now continuously monitored and displayed inside the **Setup Health** screen (under the Permissions section). You can quickly jump to System Settings from there.
- **Troubleshooting Screen**: Added a dedicated Troubleshooting Screen that guides users on how to enable the necessary hidden system permissions (or use Shizuku) to get islands working on strict Xiaomi ROMs.
- **Clearer Terminology**: Renamed the "Live Updates" section in the settings menu to **"Notification Management"** to better reflect its purpose and avoid confusion with native Live Update engines.
- **Spanish Translations**: Added full Spanish translations (`es-rES`) for all the new troubleshooting dialogues, setup health checks, and notification management settings.

---
### What's Changed
* fix(service): resolve WhatsApp duplication and update flashing/crashes by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/200
* Fix: call islands lingering, permanent island flicker, and system cr by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/201
* fix: implement Featured Notification diagnostics and stability refine… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/202

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.5.0...v0.5.1

---

## v0.5.0: The Live Update

Hyper Bridge 0.5.0 is a massive feature release bringing full support for Native Live Updates, CN ROMs, a completely overhauled theme engine, dedicated layouts, and major system improvements. 

### 🌟 Headline Features

* **⚡ Native Live Updates Support**
  * Full support for Native Android 16/HyperOS Live Updates.
  * *Requirement*: Requires HyperOS  `3.0.3xx+` or higher.
  * Added as a brand new option in the Engine Selector (available globally or per-app), allowing you to choose between the custom "Xiaomi Featured Design" or native system Live Updates.

* **🇨🇳 Full CN ROM Support (Sui & Shizuku)**
  * Added a dedicated workaround using **Sui and Shizuku** allowing users on HyperOS CN (Chinese) ROMs to fully enjoy Hyper Islands without needing native system support.
  * Ensures seamless network operations and bypasses regional limitations on notifications.

* **🧠 Intelligent Permanent Island**
  * **Always Visible**: You can now choose to keep the empty island permanently on your screen even when there are no active notifications.
  * **Auto-Hide Logic**: The permanent island is smart—it automatically hides itself whenever an active widget is shown on the screen to prevent awkward UI overlaps.
  * Customize the width of the permanent island directly from the settings to perfectly match your camera cutout.

* **🎨 Theme Engine & Color Customization Improvements**
  * **New HSL Color Picker**: Replaced standard hex fields with a beautiful new HSL (Hue, Saturation, Lightness) bottom sheet color picker for ultra-precise theme customization.
  * **Engine Selection**: You can now choose between the "Xiaomi Featured Design" or "Native Android Live Updates" on a per-app basis or globally.
  * **Layered Behavior Controls**: Set custom timeouts and popup logic directly within themes.
  * **Shizuku Toggle**: Added the Shizuku workaround toggle directly to the Theme Editor Engine tab for easy access.

* **⬇️ Dedicated Downloads & Text Progress**
  * **New Download Layout**: Downloads now have a completely separated layout and visual design from standard progress bars, finishing with a satisfying "Green Tick" animation.
  * **Text Progress Support**: The engine now parses raw percentage text (e.g., "12%") from notifications, allowing apps that don't use native progress bars to still trigger the island.
  * **Smart Filtering**: Text-based progress is strictly filtered to store and installer downloads to prevent false triggers on regular status notifications.

* **⚙️ Advanced Island Behaviors & DND**
  * **Do Not Disturb (DND)**: You can now enable DND mode to suppress island popups when you don't want to be interrupted.
  * **Remove Original Notification**: A highly requested new option allows you to automatically remove the original system notification when it's being displayed in the Island, keeping your status bar completely clean.
  * **Custom Heads-up Popups**: You can now define exactly how long the floating "heads-up" popup shows before smoothly transitioning back into the collapsed island.

* **💡 Smart Icon Tinting**
  * Implemented a new detection system that automatically analyzes extracted app notification icons. If an icon is dark or monochrome (making it invisible on the black island background), the system will intelligently tint it white.

### 🛠 System, UX & Bug Fixes

* **New Onboarding Experience**: Completely redesigned the onboarding flow into an 11-page guided setup, making it significantly easier to grant critical permissions, configure engines, and set up island behaviors on your first launch.
* **Direct Boot Support**: The service now supports Direct Boot (`LOCKED_BOOT_COMPLETED`), meaning it starts immediately and reliably after a device restart—even before you unlock your phone for the first time.
* **Widget Enhancements**: 
  * Added a "Favorites" system and "Recommended" filter for the Widget Picker to quickly find island-compatible 1x4 and 2x4 widgets.
  * Added a "Kill Active Widgets" action to instantly dismiss all running overlays.
* **Messaging Fixes**: 
  * Fixed missing sender avatars in apps like Telegram (now accurately extracts `"sender_person"` data).
  * Resolved issues where grouped notifications (chat summaries) failed to trigger the island.
  * Fixed island disappearance bugs caused by notification update race conditions (e.g., rapid progress updates).
* **Navigation 3 Migration**: Fully migrated app routing to AndroidX Navigation 3, resulting in faster, smoother screen transitions and predictive back gesture support.

### 🌍 Localization
* Added full **French** localization.
* Updated strings across Spanish, Traditional Chinese, Italian, Indonesian, Portuguese, Hungarian, and more for all the new features.

### What's Changed
* master by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/126
* Feat/color picker by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/127
* feat(widget): add favorites, recommended filtering, and update notice by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/128
* Feat/live updates by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/129
* build: update project dependencies and gradle configuration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/134
* Feature/ux iprovement global configuration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/137
* feat(theme): enhance engine resolution and theme-persistent configuration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/147
* Feature/nav3 migration by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/152
* Feature/duplication toggle by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/153
* Feature/onboarding screen by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/155
* fix(service): refine progress notification behavior and navigation state by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/157
* feat(boot): add support for Direct Boot by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/159
* refactor(service): refine floating behavior for progress notifications by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/164
* Fix/162 bug crash unable to start service with null by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/165
* Feature/permanent island by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/179
* Beta/0 5 0 by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/190
* Dev by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/193

**Closed & Fixed Issues:**
* #21: [FEAT] Opción para desactivar las notificaciones originales (Closed by @D4vidDf)
* #72: [FEAT] 0.4.0 dev (build 5) FEATURE REQUESTS (Closed by @D4vidDf)
* #94: [FEAT] Display Hyper Island even without any notification. (Closed by @D4vidDf)
* #97: [BUG] Dose not work on Hyper Os 3CN ( Turbo 4 pro) (Closed by @D4vidDf)
* #99: [FEAT] Improved island parameters (Closed by @D4vidDf)
* #107: [FEAT] Move Navigation island design screen (Closed by @D4vidDf)
* #119: Please add Do not Disturb (Closed by @D4vidDf)
* #120: Hyper bridge double notification problem (Closed by @D4vidDf)
* #141: [BUG] Still not working on CN device (Redmi K70 Pro) (Closed by @D4vidDf)
* #146: [BUG] Double notification (Closed by @D4vidDf)
* #156: [BUG] Progress bar/Download can't close notification (Closed by @D4vidDf)
* #158: [BUG] Crash on Phone Boot (Closed by @D4vidDf)
* #162: [BUG] Crash Unable to start service with null on parameter specified as no-null (Closed by @D4vidDf)
* #163: [BUG] Download popup (Closed by @D4vidDf)
* #177: [BUG] No funciona después de la actualización del sistema (Closed by @D4vidDf)

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.4.2...v0.5.0

---

## v0.4.2: Hotfix Update

**Status:** Hotfix Release 🩹

This is a quick hotfix update to address a critical issue introduced in the recent localization update, alongside some under-the-hood improvements.

### 🛠️ Fixes & Improvements
* **Crash Fix:** Resolved a critical `UnknownFormatConversionException` crash that occurred when opening the app configuration menu while the device language was set to Traditional Chinese (Taiwan). 
* **General:** Minor bug fixes and core stability improvements to keep the Island running smoothly.

A huge thank you to the community for reporting the crash so quickly!

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/v0.4.0...v0.4.2

---

## v0.4.0: The Customization Update

**Build Date:** January 22, 2026
**Status:** Stable Release 🌟

> [!TIP]
> This is a major feature update introducing the **Theme Engine**, **Widget Support**, and a complete rewrite of the Notification Core. If you are upgrading from v0.3.x, you may need to re-grant notification permissions or battery optimizations.

---

### ✨ Highlights

### 🎨 The HyperTheme Engine
We have unlocked full customization. You are no longer limited to the default look.
* **Theme Creator:** Design your own Dynamic Island themes directly inside the app with a real-time visual editor.
* **Smart Colors:** Enable `useAppColors` to automatically extract vibrant brand colors from the notification's app icon (e.g., Green for WhatsApp, Blue for Telegram).
* **Icon Shaping:** Customize action buttons with shapes like *Squircle*, *Clover*, *Arch*, *Cookie*, and more.
* **Granular Control:** Configure specific colors for **Calls** (Answer/Decline) and override rules for individual apps.
* **Sharing:** Export your creations as `.hbr` files to share with the community.

### 🧩 Widget Support
Your favorite Android widgets now live in the Dynamic Island.
* **Pin Anywhere:** Access music controls, calendars, or weather widgets from the island layer.
* **Lockscreen Ready:** Widgets remain visible and interactive even on the lockscreen.
* **Dual Modes:** Choose between **Interactive** (real-time, high refresh) or **Snapshot** (battery-efficient) rendering.

> **⚠️ Important:** Widgets containing scrollable lists (e.g., Todo lists, Email streams) **cannot** be rendered in **Interactive Mode** due to system limitations. Please select **Snapshot Mode** for these widgets to display them correctly.

### ⚡ Notification Engine 2.0
The core listening service has been rewritten for maximum stability and performance.
* **Smart Parsing:** Fixed long-standing issues where notifications displayed package names (e.g., `com.whatsapp`) instead of message content.
* **Anti-Flicker:** Implemented content hashing to eliminate UI stuttering during rapid updates (e.g., download progress).
* **Ghost Busters:** Resolved race conditions that caused "ghost islands" to linger after a notification was dismissed.

---

### 🛠️ Improvements & Fixes

* **UI Redesign:** A completely new **"Design"** hub with fluid carousels for managing Themes and Widgets.
* **Privacy:** Added a Global Blocklist to hide specific words or spoilers from appearing on the island.
* **Navigation:** Fixed issues where "Exit Navigation" buttons were missing from the notification shade.
* **Progress Islands:** Fixed rendering issues where download/upload islands would collapse or fail to show action buttons.
* **Database:** Migrated internal storage to Room Database for better reliability and boot persistence.
* **Stability:** Fixed a `NullPointerException` crash when configuring apps via the bottom sheet.

---

### 🌍 Localization
We have moved our translation workflow to **Crowdin**! A massive thank you to everyone who contributed.

👉 **[Help translate HyperBridge on Crowdin](https://crowdin.com/project/hyper-bridge)**

* **New Languages:**
    * 🇮🇩 Indonesian (Bahasa Indonesia)
    * 🇹🇷 Turkish (Türkçe)
    * 🇸🇰 Slovak (Slovenčina)
* **Updated:** 🇧🇷 Portuguese (Brazil), 🇵🇱 Polish, 🇰🇷 Korean, 🇺🇦 Ukrainian, 🇷🇺 Russian, 🇩🇪 German.

---

### 👩‍💻 For Developers
* **Theme API:** Third-party apps (launchers, icon packs) can now apply themes programmatically using the `com.d4viddf.hyperbridge.APPLY_THEME` intent.
* **Documentation:** Check the [Theme Creation Guide](https://github.com/D4vidDf/HyperBridge/discussions/78) to learn how to build `.hbr` packages.

---

### 🤝 Contributors
Special thanks to our new contributors in this cycle:
* @alexkoala (Korean translations)
* @ItzDFPlayer (Ukrainian translations)
* @kilo3528 (Russian & German translations)
* @NIICKTCHUNS & @kacskrz (Continuous localization support)

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/0.3.1...v0.4.0

---

## v0.3.1: Backup & Polyglot Update

### What's Changed
* Added Brazilian Portuguese translation by @NIICKTCHUNS in https://github.com/D4vidDf/HyperBridge/pull/14
* Dev by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/44
* Feature/ru de language by @kilo3528 in https://github.com/D4vidDf/HyperBridge/pull/52
* Feature/ru de language by @kilo3528 in https://github.com/D4vidDf/HyperBridge/pull/54

- **Backup & Restore**: Implemented a complete system to export/import settings, blocklists, and priorities via `.hbr` JSON files.
- **Localization**: Added an in-app Language Selector and support for German (de) and Russian (ru).
- **UI Overhaul**: Updated the entire settings and onboarding experience to **Material 3 Expressive** design (Large Top Bars, increased roundness, surface colors).
- **Onboarding**: Added a Privacy Page explaining offline architecture and improved HyperOS 3.0 compatibility checks.
- **Fixes**: Resolved Navigation "Exit" button rendering as an icon instead of text, and fixed App Icon loading in the Settings screen.
- **Changelog**: Updated release notes for v0.3.1.

### New Contributors
* @kilo3528 made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/52

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/0.3.0...0.3.1

---

## v0.3.0: The Global Update

### What's Changed
* Added Polish translation by @kacskrz in https://github.com/D4vidDf/HyperBridge/pull/10
* Add Brazilian Portuguese translation (#14) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/16
* feat(nav): add layout customization and fix text alignment by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/18
* Add Brazilian Portuguese translation (#14) by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/22
* feat(a11y): improve TalkBack support and semantic navigation by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/24
* fix(service): ignore notifications showing package name as content by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/28
* fix(deps): downgrade DataStore to resolve boot persistence issues by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/29
* Updating PTBR translation by @NIICKTCHUNS in https://github.com/D4vidDf/HyperBridge/pull/30
* Added Korean translation by @alexkoala in https://github.com/D4vidDf/HyperBridge/pull/26
* fix(service): ignore placeholder notifications containing package name by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/31
* feat(blocklist): add spoiler and privacy protection and redesign conf… by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/32
* Add Ukrainian translation by @ItzDFPlayer in https://github.com/D4vidDf/HyperBridge/pull/37
* feat(data): migrate preference storage from DataStore to Room by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/43

### New Contributors
* @kacskrz made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/10
* @alexkoala made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/26
* @ItzDFPlayer made their first contribution in https://github.com/D4vidDf/HyperBridge/pull/37

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/0.2.0...0.3.0

---

## v0.2.0: The Information Update

### What's Changed
* feat: v0.2.0 Information Update - System Events, Config & Visuals by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/2


**Full Changelog**: https://github.com/D4vidDf/HyperBridge/compare/0.1.0...0.2.0

---

## v0.1.0: The Expressive Update

### What's Changed
* feat(ui): Material 3 Expressive overhaul, new navigation & localization by @D4vidDf in https://github.com/D4vidDf/HyperBridge/pull/1

**Full Changelog**: https://github.com/D4vidDf/HyperBridge/commits/0.1.0

