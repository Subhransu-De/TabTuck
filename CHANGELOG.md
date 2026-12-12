# Changelog

All notable changes to TabTuck are documented in this file.

Pull requests add their user-visible changes under Unreleased. The Release workflow moves them into a dated, versioned section and uses that section as the GitHub release notes.

## Unreleased

## [1.2.4] - 2026-12-12

### Changed

- The Bin list can sort by **Erasing soonest** as well as **Last deleted**, so tabs about to be erased no longer sit at the bottom. Each tab's countdown has a small ring that empties as its time runs out.

### Removed

- The Bin panel no longer has a "Next erase" row. It showed one tab's title, which could wrap across many lines; the countdown on each tab in the list replaces it.

## [1.2.3] - 2026-11-17

### Changed

- The Collections list in the sidebar shows only collections you made: ones you named, put in a folder, starred or locked. Each save no longer appears there as a collection of its own; its tabs stay under Recent, All tabs and Sites. Moving tabs to a new collection asks for its name. ([#22](https://github.com/Subhransu-De/TabTuck/pull/22))
- Sites are named without any built-in list of site names. A site uses the name its pages declare (such as `og:site_name`), then the way its titles spell its address (such as GitHub), then the first part of its address: github.com and github.io both read "Github", and example.github.io reads "Example". ([#22](https://github.com/Subhransu-De/TabTuck/pull/22))
- To read a page's declared site name, TabTuck asks for the `activeTab` and `scripting` permissions, which add no install warning. It reads only the tab you were on when you clicked the TabTuck button, used its shortcut or opened its menu. ([#22](https://github.com/Subhransu-De/TabTuck/pull/22))

### Fixed

- A user name or password written into a saved address is removed before it is saved. ([#22](https://github.com/Subhransu-De/TabTuck/pull/22))
- Letter icons for sites without a favicon are centred in their tile, and a collection's Locked note says "Can’t delete or move tabs" in full instead of cutting off. ([#22](https://github.com/Subhransu-De/TabTuck/pull/22))

## [1.2.2] - 2026-11-16

### Changed

- The extension is named "TabTuck: Save Tabs for Later" in the store and on the extensions page, and its summary says it is a private tab manager instead of promising tab groups, which TabTuck leaves alone. The toolbar and shortcuts still say TabTuck. ([#21](https://github.com/Subhransu-De/TabTuck/pull/21))
- The README says TabTuck works in any Chromium browser instead of naming Helium as its target. ([#20](https://github.com/Subhransu-De/TabTuck/pull/20))

## [1.2.1] - 2026-11-13

### Changed

- The three column titles, their lists and the line that links a chosen row to the next column now line up, and long lists fade out at their bottom edge instead of cutting the last row in half. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- Dialog titles match the buttons that open them, such as Rename collection and New folder, and the bin time note in Options says "is erased on" with the same time format as the rest of the app. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- Site names the manager makes up itself are spelled the way the sites write them, such as GitHub, arXiv and Hacker News. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- The README shows the manager in its dark and light themes. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))

### Fixed

- The line between Recent and Everything no longer draws a small squiggle. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- Pointing at the chosen row in the side list no longer makes it look unselected. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- Import / Export keeps one height when you switch between its tabs. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- An empty Bin or Starred view shows its own message instead of "Nothing saved yet". ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))
- The search field uses its own clear button instead of Chrome's. ([#19](https://github.com/Subhransu-De/TabTuck/pull/19))

## [1.2.0] - 2026-11-04

### Added

- A Bin for deleted tabs. Tabs stay there for 30 days, or for a time from 1 hour to 1 year chosen in Options, and can be restored to their collection or erased. The Bin holds up to 10,000 tabs and drops the oldest deletes first. ([#14](https://github.com/Subhransu-De/TabTuck/pull/14))
- Restore all has a menu with Restore and keep saved. ([#15](https://github.com/Subhransu-De/TabTuck/pull/15))
- The Bin shows the time left before each tab is erased, and Options says what a shorter bin time will erase before it is saved. ([#15](https://github.com/Subhransu-De/TabTuck/pull/15))

### Changed

- The manager page is rebuilt with React and shadcn/ui. Every earlier feature is kept. ([#14](https://github.com/Subhransu-De/TabTuck/pull/14))
- The manager is restyled as nested trays with a neutral accent, Inter and JetBrains Mono fonts, and larger text. ([#15](https://github.com/Subhransu-De/TabTuck/pull/15))
- Text in the manager is 15px Inter on a 22px line, one size up from 14px, and body text no longer has negative letter spacing.
- Import and Export are separate tabs, and Import has a file picker. ([#15](https://github.com/Subhransu-De/TabTuck/pull/15))
- The privacy policy is rewritten in plain words and covers the Bin. ([#14](https://github.com/Subhransu-De/TabTuck/pull/14))
- Releases start from a manual workflow on `main` that picks the next version, publishes the GitHub release from this changelog, and then submits the package to the Chrome Web Store.

### Fixed

- Text without its own size, such as plain buttons and the data notice, showed in the browser's default 12px font instead of Inter.
- Quick clicks on tab titles in one place restore one tab per click again. Before, clicks within half a second of each other were ignored. ([#15](https://github.com/Subhransu-De/TabTuck/pull/15))

## [1.1.0] - 2026-10-26

First Chrome Web Store release.

### Added

- Save the current tab with `Alt+C` or the right-click menu, which can also save all tabs to its left or right. Pinned tabs and tabs in browser groups are skipped.
- A manager page with three linked columns: the library (Recent, All tabs, Starred, collections and folders), the sites or save times of the selection, and the tabs. Open it with `Alt+Q`.
- Collections, folders with chosen icons, stars, locks, search and a view grouped by site.
- Select tabs and press Move to send them to another collection or a new one. Shift-click selects a range.
- Restore single tabs or whole collections in the same window, and copy links as a Markdown list.
- Import tabs from a list of links and export saved tabs as text.
- Delete with Undo.
- Light and dark themes that follow the system until you pick one. Fonts are bundled, so the page makes no font requests.
- A first-use notice that says what is saved and that it stays on the device. Nothing is saved until you agree.
- Fast saving, scrolling and search with libraries of tens of thousands of tabs.
