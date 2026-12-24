# TradeLedger Changelog

## [1.1.2] - 2026-12-24

### Fixed
- After the gold threshold warning was shown, a raid warning could cause a Lua error in the Blizzard raid warning frame. The gold threshold warning now uses its own frame, just below the raid warning area.

## [1.1.1] - 2026-12-04

### Changed
- Updated the Interface number to `120107` (Midnight 12.1.7).

## [1.1.0] - 2026-11-15

### Changed
- Removed the Trade channel from auto message channels → WoW blocks public channel messages sent by a timer, so they were never delivered.
- Auto messages already saved for the Trade channel are no longer sent; a notice is shown once on load and they appear grayed out in the settings list.
- Trade history recording and the gold threshold warning now work even when trade announcements are turned off.
- Trade completion and cancellation results are also printed to your own chat frame.
- The settings reset confirmation now warns that the trade history will also be cleared.
- The version shown in the settings title and load message is now read from the TOC.

### Fixed
- Editing and saving a disabled auto message turned it back on.
- Pressing Esc in the gold threshold input still saved the edited value.

### Removed
- The test data command `/tl testdata` (it added fake entries to the real trade history and auto messages).
- Legacy `TradeAnnounceDB` migration code that no longer worked.

## [1.0.2] - 2026-10-18

### Changed
- Updated the Interface number to `120105` (Midnight 12.1.5).

## [1.0.1] - 2026-08-15

### Changed
- Updated the Interface number to `120100` (Midnight 12.1).

## [1.0.0] - 2026-04-15

### Added
- Trade completion/cancellation announcements to chat channels
- Trade history ledger with up to 50 entries
- Auto message system with timer-based broadcasting
- Multi-channel support (Party, Raid, Guild, Whisper)
- Gold threshold filtering for announcements
- Settings panel with subcategories (Trade Alerts, Trade History, Auto Message)
- Korean (koKR) and English (enUS) localization
- Minimap icon via custom addon icon

### Changed
- Renamed from TradeAnnounce to TradeLedger
- Added MIT license
