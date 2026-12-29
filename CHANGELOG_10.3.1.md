# SmartStore 10.3.1 — UI/UX & localization refinement

## Changes
- Kept the 10.3 visual identity and refined typography for multilingual use: Arabic uses the bundled Noto Kufi Arabic family; French and English use the native Latin sans-serif family for clearer, more natural text rendering.
- Expanded the central Arabic/French/English translation dictionary for legacy UI labels, operational screens, reports, imports, printing, stock, customers, suppliers, cash, and onboarding.
- Routed static Arabic labels in Compose `Text` elements through the shared translation helper so they follow the selected app language.
- Preserved the existing three supported locales (Arabic, French, English), RTL/LTR locale direction handling, database schema, data model, and permanent-signing configuration.
- Incremented Android version to `10.3.1` (`versionCode 100301`).

## Validation notes
- Source-level checks are performed on the edited Kotlin/XML project. A signed APK build still requires the user's existing permanent keystore and credentials; those secrets are intentionally not included in this source archive.
