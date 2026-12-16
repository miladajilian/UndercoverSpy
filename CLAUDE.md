# UndercoverSpy support pages

The **public** pages the stores link to, served by GitHub Pages from `main` at
`https://miladajilian.github.io/UndercoverSpy/`. Family rules and skills: `../CLAUDE.md`.

## Rules

- **URLs are live** in App Store Connect, Google Play and the apps. Never rename or delete a published file or
  this repo. Add new files instead.
- One file per language: `privacy-policy-<lang>.md`, `support-<lang>.md`; English has no suffix. Languages and
  codes match the apps (`en`, `es`, `fr`, `pt`, `it`, `sv`, `de`, `nl`, `da`, `nb`, `pl`, `tr`, `ja`, `ko`,
  `zh-Hant`, `fa`, `ar`).
- Drafts for iOS are written in `../ios/marketing/privacy-policy/` and `../ios/marketing/support/`, then copied
  here. Keep both the same.
- Android gets its own `privacy-policy-android.md` (as `atticmind-support` does) once
  `play-policy-insights` has audited the Android app: Play and Apple disclose different things (Google Play
  services, RevenueCat, notifications).
- Be exact about data: say what RevenueCat and the stores process; never claim "no data collected" unless the
  audit proves it for that platform.
- Update "Last updated" when content changes. Everything here is public as soon as it's pushed, so ask first.

## Skills

| When | Skill |
|---|---|
| Android privacy policy and Play Data safety | `android-skills:play-policy-insights` (run in `../android`) |
| Support and help text | `design:ux-copy` |
