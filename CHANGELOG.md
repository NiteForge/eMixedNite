# Changelog

All notable changes to the **eMixedNite Reforged** theme for Playnite will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- **NiteSteam & CheckDLC Tab Support**: Added dedicated **NiteSteam** (`NiteSteam_NiteSteamHubPanel`) and **DLC** (`CheckDlc_PluginListDlcAll`) tabs to `DetailsViewGameOverview.xaml`.
- Modernized .NET SDK-style project file (`Theme.csproj`) targeting .NET Framework 4.6.2 and Playnite SDK 6.18.0.
- Strict Content Security Policy (CSP) in `DescriptionView.html` restricting scripts, frames, and plugin execution in web views.
- Smooth pixel scrolling (`VirtualizingPanel.ScrollUnit="Pixel"`) and container recycling (`VirtualizingPanel.VirtualizationMode="Recycling"`) for `LibraryGridView`, `LibraryDetailsView`, `ListBox`, `ListView`, and `SearchView`.

### Changed
- Updated `ThemeApiVersion` to `2.10.0` in `theme.yaml`.
- Synchronized localization keys with Playnite 10 Desktop API 2.10.0 in `LocSource.xaml`.

### Fixed
- **NiteForge Reforged Plugin ID Compatibility**: Upgraded `PluginStatus` triggers in `DetailsViewGameOverview.xaml` to `MultiDataTrigger` so **CheckDLC Reforged** (`goover_CheckDLCNG_Plugin`), **GameActivity Reforged** (`goover_GameActivityNG_Plugin`), and **ThemeExtras Reforged** (`goover_ThemeExtrasNG_Plugin`) work seamlessly alongside upstream IDs.
- **Titleless Dialogs & Performance**: Upgraded `StandardWindowStyle.xaml` to a clean 2-row grid layout that automatically collapses `TitleBarBorder` on titleless `ProgressWindow` dialogs, and switched `DetailsViewGameOverview.xaml` `DropShadowEffect` from `Quality` to `Performance` bias.
- Fixed YAML syntax and indentation errors in `theme.yaml`, `themeExtras.yaml`, and `changelog.yaml`.
- Removed broken preset reference to nonexistent `Images/applogo_eMixedNiteMC.png`.
- Fixed missing resource key definitions in `GlobalResources.xaml` and `ControlGalleryView.xaml`.

---

## [4.0.0] - 2026-04-26

### Added
- Plugin support for **GOG Second Class Game Watcher** (darklinkpower).
- Missing library banners: FitGirl, DODI, RexaGames.
- Updated translations: Portuguese (cesarjuniorgravatai), Ukrainian (SmithMD24).
- Updated Theme API to 2.8.0.

### Fixed
- Performance optimizations: smoother transitions when selecting games, reduced memory footprint.
- Fixed Background Changer animated background not displaying properly.

---

## [3.96.0]

### Added
- Updated French localization.
- Added `LOCGameViewWebViewTitle` for Web Explorer plugin.

---

## [3.95.0]

### Added
- Support for Web Explorer plugin.
- Added trigger to disable game background visibility when video playback is active.

---

## [3.91.0]

### Added
- 2K display optimizations for constants and plugin settings.
- Added option to disable Windows 11 rounded corners via ThemeOptions.

### Fixed
- Fixed margin alignment in options title for ThemeOptions plugin.
