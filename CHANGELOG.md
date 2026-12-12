# Changelog

All notable changes to CallScribe are documented here.

## [0.8.0](https://github.com/timdixon82/CallScribe/compare/v0.7.1...v0.8.0) (2026-12-08)


### Features

* live notes with optional screenshots ([ddf4628](https://github.com/timdixon82/CallScribe/commit/ddf46281b4dcfaf5941f058988e228524742a429))
* live notes with optional screenshots under the screen preview ([f041659](https://github.com/timdixon82/CallScribe/commit/f041659046318b351389c029f28493ea8d0822a8))
* switch right pane between Controls and Settings, Source rows quick start ([1ef235b](https://github.com/timdixon82/CallScribe/commit/1ef235b06ea632c9daff0bb5f44b754bf57583f2))


### Bug Fixes

* **build:** copy Transformers.js 4 wasm files from nested onnxruntime-web ([a771e17](https://github.com/timdixon82/CallScribe/commit/a771e1771a86a71107ee3d1ff18c8d4fd2ff9ee3))
* **build:** ship the asyncify ONNX Runtime build Transformers.js 4 loads ([e1e28ea](https://github.com/timdixon82/CallScribe/commit/e1e28ea93f01e8d8fd917bc98f2799f98407abc4))
* **build:** ship the asyncify ONNX Runtime build Transformers.js 4 loads ([64afca4](https://github.com/timdixon82/CallScribe/commit/64afca4567e89866ee38c67a897b18e3920c740e))
* **build:** support Transformers.js 4 and remove vulnerable tar ([0a91938](https://github.com/timdixon82/CallScribe/commit/0a9193889ca72cf62bb3320070f3c8ddf2e8ce2e))
* **ci:** skip the onnxruntime-node GPU download on install ([e0c00ff](https://github.com/timdixon82/CallScribe/commit/e0c00ff5477bf8c2c574b87148f0607d50150f11))
* **ci:** skip the onnxruntime-node GPU download on npm ci ([940aa53](https://github.com/timdixon82/CallScribe/commit/940aa5338332bf091786af456f7cd8ce5d430675))
* collapse newlines in note subtitle cues ([ae301b1](https://github.com/timdixon82/CallScribe/commit/ae301b1652e90435d73c3f7073de71d9fb0b30af))
* cover the whole call in meeting-notes summaries ([56cad8e](https://github.com/timdixon82/CallScribe/commit/56cad8efbecf1472a43f09d5f4ffd3a7f46fb0a8))
* meeting-notes summary covers the whole call ([0307a1d](https://github.com/timdixon82/CallScribe/commit/0307a1daba861097ff4ca21d73d1b4b0da66d15a))
* move CUDA skip to CI env and escape heading-like note text in Markdown ([b39f77c](https://github.com/timdixon82/CallScribe/commit/b39f77c07f7a75b8a1924d4d5f8a1b634b3e75a0))
* raise summary merge threshold to 0.7 and score each pair once ([b750b75](https://github.com/timdixon82/CallScribe/commit/b750b75219a94e962609e20b1ee8c6d86168efad))
* set min-release-age in npmrc for semgrep rule ([27f0f90](https://github.com/timdixon82/CallScribe/commit/27f0f90e96475965247604e8dd9d940b010138e3))
* skip onnxruntime-node CUDA binary download in npm ci ([f02e814](https://github.com/timdixon82/CallScribe/commit/f02e814e0a0808b9a4337ed6a448a10757deda6c))
* skip onnxruntime-node CUDA download so npm ci passes in CI ([6b49714](https://github.com/timdixon82/CallScribe/commit/6b49714353d3505dc2a4068095c782d67ed86d34))

## [0.7.1](https://github.com/timdixon82/CallScribe/compare/v0.7.0...v0.7.1) (2026-11-16)


### Bug Fixes

* store model files under app-specific cache names ([d46e71c](https://github.com/timdixon82/CallScribe/commit/d46e71c7e46dc3582e92219f815cef989ee6a33d))
* store model files under app-specific cache names ([bad4dea](https://github.com/timdixon82/CallScribe/commit/bad4dea6b87c78b91d8efe929a42498564cee7cc))

## [0.7.0](https://github.com/timdixon82/CallScribe/compare/v0.6.0...v0.7.0) (2026-11-15)


### Features

* Content Security Policy and hardening (batch 4) ([4642671](https://github.com/timdixon82/CallScribe/commit/4642671076115bd8cbebfcc7ca4e0e0d03170c30))
* Content Security Policy, diarizer cache re-verification, privacy page update ([094e19d](https://github.com/timdixon82/CallScribe/commit/094e19d6c65920050eed83c114468b881357286d))
* delete-all-data control, export title cleaning, subtitle fixes, export and OCR e2e tests, release permissions ([51b2157](https://github.com/timdixon82/CallScribe/commit/51b21573ad0a1fa3f8e157922d1c24eec0eccc07))
* run text recognition in an isolated frame built by the service worker ([b162a74](https://github.com/timdixon82/CallScribe/commit/b162a7431f48bf7424a3213860ef6520aa47942a))
* run text recognition in an isolated frame built by the service worker ([eb6c741](https://github.com/timdixon82/CallScribe/commit/eb6c7416feaf34275b2a3bf35439713b17a0e662))
* run the OCR engine in a blob worker inside the sandboxed frame so a hung job cannot freeze the page ([e264d90](https://github.com/timdixon82/CallScribe/commit/e264d90cc3bc02172e18cce06e34cfa6ffef067a))


### Bug Fixes

* annotate the two required wildcard postMessage targets for semgrep ([75f2ef0](https://github.com/timdixon82/CallScribe/commit/75f2ef064345cd740c29198aee4ffe8c1272fc6e))
* atomic session delete and import, print via sandboxed iframe ([277b18d](https://github.com/timdixon82/CallScribe/commit/277b18dfb1cee63b3e624ccf1e63d552d5f8f6aa))
* atomic session delete and import, print via sandboxed iframe ([210f7b6](https://github.com/timdixon82/CallScribe/commit/210f7b67cf5047f2f5220eb03dace315f87be221))
* batch 6 final fixes (erase all, export cleaning, subtitle fixes, release permissions, export tests) ([d3f1839](https://github.com/timdixon82/CallScribe/commit/d3f18398a0d0a1698900e5189e705ec6cdf9991c))
* cache closing bracket in findDataUrl so import scan is linear ([122c704](https://github.com/timdixon82/CallScribe/commit/122c704f47b79d3dbdaaa2be24e3e96f2af18290))
* cap decoded image size on import, catch service worker cache.put rejections, guard build id placeholder ([d8bf5a3](https://github.com/timdixon82/CallScribe/commit/d8bf5a36d91b123e8ca0f98f89a724b20d5e4c48))
* erase-all touches only this app's caches and service workers, reserved file names, focus and screen reader fixes, orphan screenshot import, privacy wording ([088d6e6](https://github.com/timdixon82/CallScribe/commit/088d6e6f4307d964360fad60d7f54de81c785dc9))
* give the hidden import file input an accessible name ([85d571b](https://github.com/timdixon82/CallScribe/commit/85d571bd58bd882e50997d5e0e7aaba61b6057fc))
* keep keyboard focus on the OCR switch while OCR starts, use the real reveal path in the e2e test, use PROTOCOL_VERSION in the worker, note blob: in the frame script-src ([d594bbf](https://github.com/timdixon82/CallScribe/commit/d594bbfe58ff095cc456c24ba1eaceb1af48e2da))
* keyboard-operable import button, remove Playwright start race, CI timeout ([fdcc33e](https://github.com/timdixon82/CallScribe/commit/fdcc33e4718f8fa01524454d2887108c2b445d1b))
* linear-time Markdown import, import size caps, safer print frame ([b07326a](https://github.com/timdixon82/CallScribe/commit/b07326a59cee3ade63c45acf79409dba56227061))
* pin model downloads, verify diarizer hashes, serve runtime locally ([9217921](https://github.com/timdixon82/CallScribe/commit/921792190051b413bbfbbc33a11f7e211e389529))
* pin model downloads, verify diarizer hashes, serve Transformers.js runtime locally ([7c4cc0b](https://github.com/timdixon82/CallScribe/commit/7c4cc0b7178dd7136bc01987d44c580e5a90f61f))
* stable CSP e2e, honest worker host test, privacy wording, meta tag limits ([b472111](https://github.com/timdixon82/CallScribe/commit/b4721118335504bcb1c7a493541a96dc15917368))
* WebGPU adapter check and wasm fallback, network-first service worker, CSP trim, screenshot size on import ([c8b93f5](https://github.com/timdixon82/CallScribe/commit/c8b93f5810525c9ec77baedc1191c346a1470f19))

## [0.6.0](https://github.com/timdixon82/CallScribe/compare/v0.5.0...v0.6.0) (2026-11-14)


### Features

* streamline workspace and Summary generation ([a4d2589](https://github.com/timdixon82/CallScribe/commit/a4d25891b78e5e886e663b30e35c7008be05259a))
* streamline workspace and Summary generation ([830041f](https://github.com/timdixon82/CallScribe/commit/830041fbf41681edd3986ee59406a19b9a912be7))

## [0.5.0](https://github.com/timdixon82/CallScribe/compare/v0.4.2...v0.5.0) (2026-11-13)

### Features

* Make Markdown with embedded screenshots the default transcript export.
* Add Microsoft Word transcript export with timestamps, speaker labels, embedded screenshots and alternative text. Exports include the full transcript regardless of display filters.
* Add an accessible What’s new page covering the latest exports and recent capture-workspace improvements.

### Bug Fixes

* Preserve the full changelog destination when updating old repository links, and link directly to it from the footer.
* Use the current CallScribe website address in export provenance.

## [0.4.2](https://github.com/timdixon82/CallScribe/compare/v0.4.1...v0.4.2) (2026-11-13)

### Bug Fixes

* Make the capture summary actionable: share a screen directly, or move keyboard focus to microphone, sharing and screenshot settings. Screenshot setup guides users to sharing first, then opens the mode selector once connected.

## [0.4.1](https://github.com/timdixon82/CallScribe/compare/v0.4.0...v0.4.1) (2026-11-13)

### Bug Fixes

* Preserve native Space activation on focused buttons and disclosures during recording. The global pause/resume shortcut continues to work from page content.

## [0.4.0](https://github.com/timdixon82/CallScribe/compare/v0.3.0...v0.4.0) (2026-11-13)

### Features

* Add a two-column capture and transcript workspace that stacks at narrow widths and browser zoom, with one page scrollbar and direct navigation links.
* Show live microphone, app-audio and screenshot state beside a single set of visibly labelled transcription controls. Distinguish microphone exclusion, blocked access, and screen sharing without audio.
* Keep advanced recognition, voice processing, screenshot, preview and meeting-notes options available through disclosures; show interval and OCR detail only when relevant.

### Bug Fixes

* Keep the microphone connection checkbox labelled beside its selector, retaining native switch behaviour.
* Preserve unchanged transcript entries and editing focus as updates arrive; provide useful empty states.
* Pause screenshot capture with transcription, and return keyboard focus to the next available action after Record or Stop.
* Rotate the application shell cache so existing installations receive the new layout without removing saved transcripts or downloaded models.

## [0.3.0](https://github.com/timdixon82/CallScribe/compare/v0.2.38...v0.3.0) (2026-11-13)


### Features

* add local AI meeting minutes ([73371f1](https://github.com/timdixon82/CallScribe/commit/73371f1f0da8ec530c91f4773d38585bc9bdc5d8))
* **minutes:** add local AI meeting minutes ([d361973](https://github.com/timdixon82/CallScribe/commit/d361973ccf9f2e4e2bb292c7292ffc52238e2cb1))


### Bug Fixes

* **a11y:** expose standalone notes heading ([cc42d98](https://github.com/timdixon82/CallScribe/commit/cc42d98e26fe8a8315e94c815f25662f3a815a55))
* **a11y:** preserve meeting notes heading order ([e839f3c](https://github.com/timdixon82/CallScribe/commit/e839f3cca54f23609c84865398c0458999418254))
* **export:** safely escape generated HTML ([029124a](https://github.com/timdixon82/CallScribe/commit/029124a9aa6f6a132b512d71a94d2b77ba5e743f))

## [0.2.38](https://github.com/timdixon82/CallScribe/compare/v0.2.37...v0.2.38) (2026-11-12)


### Bug Fixes

* **deps:** update ocr-browser and onnxruntime-web, hold back vite 8 and transformers 4 ([#12](https://github.com/timdixon82/CallScribe/issues/12)) ([9d0e473](https://github.com/timdixon82/CallScribe/commit/9d0e473444b7a9f5e295873b98f35ffa5a0da9d3))

## [0.2.37](https://github.com/timdixon82/CallScribe/compare/v0.2.36...v0.2.37) (2026-11-06)


### Bug Fixes

* **deps:** point Dependabot at CallScribe's real manifests ([#9](https://github.com/timdixon82/CallScribe/issues/9)) ([47364ef](https://github.com/timdixon82/CallScribe/commit/47364ef582d9ba0475b70176aa29972e86379929))

## [0.2.36](https://github.com/timdixon82/CallScribe/compare/v0.2.35...v0.2.36) (2026-11-05)


### Bug Fixes

* **release:** add release-please config and manifest ([#4](https://github.com/timdixon82/CallScribe/issues/4)) ([2e09827](https://github.com/timdixon82/CallScribe/commit/2e0982758ee8e7c85eee45f7ff19fbe3920a5bd4))
* **release:** keep index.html version in step with release-please ([#7](https://github.com/timdixon82/CallScribe/issues/7)) ([052e43d](https://github.com/timdixon82/CallScribe/commit/052e43d106166975a5ca6df021714ca89ac223bd))

## [0.2.35] - 2026-10-30

### Added

- Added discoverable transcript keyboard shortcuts: `/` search, `R` record or resume, `Space` pause or resume, `S` stop, `N` new transcript, `C` capture screen, `M` microphone transcript mute, `E` export, and `?` for the in-app shortcut list.
- Added shortcut details to Help, button hover/focus tips, and accessible button names.

### Changed

- Made every button in both transcript action rows the same width.
- Moved the visible speaker-separation status into People and speaker labels, retaining its screen-reader announcement.

## [0.2.34] - 2026-10-28

### Fixed

- Kept the OCR switch and OCR-detail selector as separate screen-capture settings, preventing the detail selector from being inserted inside the switch label.
- Rebuilt the screen-capture settings as an aligned two-column grid and rotated the service-worker cache for the corrected layout.

## [0.2.33] - 2026-10-28

### Fixed

- Replaced custom-drawn capture and processing switches with native checkbox switches, so browsers and Windows High Contrast provide the visible control state, focus indicator and accessible name.
- Rotated the service-worker cache so returning visitors receive the updated control markup.

## [0.2.32] - 2026-10-27

### Fixed

- Made every manual screenshot control run its own capture action and show its result in the Transcript section.
- Reduced OCR work for tall and high-resolution shared screens, and removed an unnecessary image decode before recognition.

## [0.2.31] - 2026-10-27

### Changed

- Made Speaker assignment use the same disclosure layout as the other collapsible sections.
- Moved transcript announcements into Transcript options, above the filter and display settings.

## [0.2.30] - 2026-10-27

### Improved

- Removed an unnecessary WebP encode and image decode before local OCR, passing resized screen pixels directly to the OCR model instead.

## [0.2.29] - 2026-10-27

### Added

- Added an OCR detail choice: Fast, Balanced (the default), or Detailed. It resizes only the temporary OCR input, while keeping saved screenshots at full quality.

## [0.2.28] - 2026-10-27

### Changed

- Kept recognised screenshot text as accessible image alternative text and in its separate OCR transcript entry, without repeating it visually beneath the screenshot.

## [0.2.27] - 2026-10-27

### Fixed

- Accepted the current local OCR library result object as well as the older line-array response, restoring screenshot OCR text extraction.

## [0.2.26] - 2026-10-26

### Fixed

- Applied the microphone icon state to both Transcript control rows.

## [0.2.25] - 2026-10-26

### Changed

- Replaced the mic-in-transcript labels with accessible microphone and crossed-microphone icons.
- Renamed Share app audio to Share App and positioned the Capture control beneath the live screen preview.

## [0.2.24] - 2026-10-26

### Changed

- Restored the mic-in-transcript mute control beside both transcript control rows.

## [0.2.23] - 2026-10-26

### Changed

- Added screen-capture controls above and below Transcript, alongside the duplicate recording controls.

## [0.2.22] - 2026-10-26

### Fixed

- Kept the duplicate recording controls above and below Transcript, rather than placing one set in Capture settings.

## [0.2.21] - 2026-10-26

### Changed

- Renamed the project and GitHub repository to CallScribe.
- Updated the project wiki, README, exports, and published information pages to use the CallScribe name and repository link.

### Added

- Added the Apache-2.0 licence and third-party notices, including the separate model-licence position.

## [0.2.20] - 2026-10-25

### Changed

- Styled Speaker assignment as the standard collapsible section used elsewhere in the app.
- Displayed the recording controls both in Capture settings and beneath the transcript.
- Kept Capture screen now directly below screen sharing as a full-width button with a permanent icon and text label.
- Removed the redundant CallScribe page heading above Capture settings.

## [0.2.19] - 2026-10-25

### Fixed

- Removed the previous product name from the CallScribe header.

## [0.2.18] - 2026-10-25

### Changed

- Introduced the CallScribe name in the browser title, app heading, and site header.
- Added the CallScribe waveform logo to the header, plus a favicon and Apple touch icon.

## [0.2.17] - 2026-10-25

### Changed

- Made Audio Only the default Screen capture mode and moved the manual screenshot control beneath the live screen preview.
- Rebuilt transcript options as a collapsible advanced area with separate source filters and display checkboxes.
- Made Speaker assignment collapsed by default, with a saved-name type-ahead field and only Add, Remove, and Clear actions.
- Restored transcript controls above export and simplified microphone capture controls.

### Fixed

- Made removing or clearing people from selected blocks also remove their automatic speaker labels.
- Downloaded the local speaker-separation model automatically when automatic separation is turned on.

## [0.2.16] - 2026-10-25

### Changed

- Replaced operational toggle buttons with labelled Apple-style switches, while retaining the separate button-label control.
- Placed automatic speaker separation with the microphone controls.
- Simplified detected-speaker naming to a type-ahead text field that saves new names when focus leaves the field.
- Made transcript display denser: short source names, time-only timestamps, plain speaker labels, and switches to show or hide speaker labels, times, and sources.
- Kept People and speaker labels directly below Prior Sessions.

## [0.2.15] - 2026-10-25

### Added

- Added optional, browser-local automatic speaker separation using the NVIDIA Nemotron ONNX model with timestamp-level transcript alignment.
- Added saved local people, one-time per-call detected-speaker naming, manual reassignment, overlapping-speaker labels, and a transcript-only speaker-label visibility filter.
- Added timestamp word data from the transcription worker so automatic labels can align to transcript text rather than coarse blocks.

### Privacy

- Speaker separation is opt-in, downloads its model only when requested, does not create voiceprints or recognise people across calls, and clears temporary call audio when the call ends.

## [0.2.14] - 2026-10-25

### Fixed

- Rotated the service-worker cache so returning visitors receive the current app shell after a release.

## [0.2.13] - 2026-10-25

### Fixed

- Aligned the microphone controls, removed duplicate Transcript content and session actions, and made Prior Sessions match the other primary disclosure panels.
- Kept paired visual states for toggle controls and restored the page-with-text / blank-page icon pair for button labels.

## [0.2.12] - 2026-10-25

### Changed

- Moved all-screenshot downloads into the export format selector and removed the separate action button.

## [0.2.11] - 2026-10-25

### Fixed

- Moved audio processing into the microphone control row and placed synchronised transcript-mute controls beside both screen-capture actions. Completed the audit of paired on/off toggle icons.

## [0.2.10] - 2026-10-25

### Fixed

- Made Prior Sessions use the same primary disclosure styling and placed the transcript summary below Search and source filters, only while a session is active.

## [0.2.9] - 2026-10-25

### Changed

- Renamed History to Prior Sessions, removed the redundant TXT action from each session row, and standardised the main collapsible section titles.

## [0.2.6] - 2026-10-25

### Fixed

- Serialised OCR recognition requests so overlapping screenshots cannot reuse an ONNX session and fail with “Session mismatch”.

## [0.2.5] - 2026-10-25

### Changed

- Made Capture settings, Transcript, and History collapsible, and replaced the label eye control with page-with-text and page-without-text icons.

## [0.2.4] - 2026-10-25

### Changed

- Renamed the initial area to Capture settings and moved saved transcripts into a dedicated History section between Transcript and Diagnostics.

## [0.2.3] - 2026-10-25

### Changed

- Kept model and spoken-language selection visible, with model details collapsed by default and automatic download when a missing model is selected.
- Replaced ambiguous capture controls with paired state icons, gated screen capture until screen sharing is selected, and moved voice settings beside audio processing.
- Consolidated exports into a format selector and single Export button; exports now include model, processing settings, and app provenance.

## [0.2.2] - 2026-10-25

### Changed

- Rebuilt the controls as one page: Models, Voice settings, and Diagnostics are inline expandable sections.
- Reworked Share Screen and Audio so screen selection comes first, followed by the independent screen-capture setup switch.
- Made recording, microphone, mute, audio-processing, and button-label states more visually explicit, with icon-only defaults and hover/focus names.

## [0.2.1] - 2026-10-25

### Changed

- Made icon labels optional across the capture and transcript controls, with hover and keyboard-focus names retained.
- Added a transcript-only microphone mute that does not affect call applications such as Zoom.
- Added a screen-capture master control, disabled dependent controls when it is off, and clarified that screen audio is required to transcribe the other participant.
- Improved the settings icon and aligned buttons with adjacent input fields.

## [0.2.0] - 2026-10-25

### Added

- Screen capture controls, local OCR, and manual, periodic, or change-triggered screenshots.
- Portable Markdown exports with embedded screenshots and OCR text, plus individual screenshot downloads.
- An optional compact-label preference for transcript controls.

### Changed

- Reorganised the capture and transcript controls for clearer keyboard and visual navigation.
- Added the visible footer version, sourced from `src/version.js`.
