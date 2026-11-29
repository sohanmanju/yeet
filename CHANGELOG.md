# Changelog

All notable changes to yeet will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.3.2] - 2026-11-29

### Improved
- Rewrote the README with concise installation, usage, and safety guidance
- Added a system cache scan screenshot

## [0.3.1] - 2026-07-04

### Fixed
- Narrowed cache cleanup to true cache-only targets
- Removed broad app-data, log, trash, temp, runtime-version, and package-store paths from `caches`
- Fixed cache selector regressions for items without file-only attributes

### Improved
- Workflow menu now uses arrow-only selection
- Safer contents-only deletion for shared cache roots
- Added regression coverage for cache exclusions and selector behavior

### Added
- Snyk security scan in GitHub Actions

## [0.3.0] - 2026-06-28

### Added
- Project artifact purge workflow for build outputs and dependency caches
- Installer cleanup workflow for downloaded installers and app bundles
- Leftovers cleanup workflow for uninstalled macOS apps
- Non-interactive workflow execution with `--workflow`
- JSON output mode with `--json`
- Cleanup history stored at `~/.config/yeet/history.jsonl`

### Improved
- Disk explorer bookmarks, path-aware filtering, and richer item info
- Unified deletion safety checks for protected paths
- Cleaner workflow dispatch and shared deletion handling
- More efficient project and Xcode metadata scans

## [0.2.2] - 2025-01-06

### Fixed
- Fixed disk explorer list overflowing past terminal bounds
- Enabled full-screen mode for proper UI containment
- Made viewport size dynamic based on terminal height (was fixed at 20 items)
- Arrow keys and vim navigation now properly scroll through all items

## [0.2.1] - 2025-01-06

### Fixed
- Fixed "System Cache" deletion timing out or failing with permission errors on macOS
  - The generic `~/Library/Caches` entry was removed (contained protected subdirectories)
  - Individual caches inside are still scanned and deletable
- Increased trash operation timeout from 30s to 120s for large directories
- Improved error messages for permission and timeout failures

### Added
- New cache definitions: Playwright Cache, node-gyp Cache, App Updater Caches
- Permissions documentation in README explaining which paths require sudo

## [0.2.0] - 2025-01-05

### Added

#### Disk Explorer (New Feature)
- **Interactive disk explorer** - Browse your filesystem by size with a tree-style interface
- **Keyboard-driven navigation** with vim-style keybindings (j/k/h/l)
- **Breadcrumb navigation** showing your current path
- **Lazy loading** of directory sizes with background calculation
- **Multi-select across directories** - select items in different folders before batch delete
- **Filter by name** (`f`) - quickly find items matching a pattern
- **Filter by age** (`a`) - show only items older than N days
- **File type breakdown** (`e`) - see size distribution by file extension
- **Item info panel** (`i`) - detailed information about selected item
- **Help overlay** (`?`) - full keyboard shortcuts reference

#### Move to Trash
- **Safe deletion by default** - items are moved to system trash instead of permanent deletion
- Works on macOS (Finder trash), Linux (freedesktop.org spec), and Windows (send2trash)
- Can be recovered from trash if deleted by mistake
- Configurable via `~/.config/yeet/config.toml`

#### Configuration File
- New `~/.config/yeet/config.toml` for persistent settings
- Configure: start path, size thresholds, trash behavior, cache settings
- Settings are remembered across sessions

#### Export to JSON
- Export scan results with `--export results.json`
- Use `--export -` to output to stdout for scripting
- Includes file sizes, paths, modification dates, and percentages

#### Xcode Cleanup (macOS)
- Clean **Simulator Runtimes** - often 5-10+ GB each
- Clean Device Support files
- Clean Derived Data
- Clean Archives
- Clean Documentation Cache
- Clean Device Logs
- Smart detection of "latest" versions to keep

### Improved

#### Performance
- **5x faster directory size calculation** - now uses native `du` command instead of Python file walking
- **Parallel size calculation** - uses thread pool for concurrent directory scanning
- **Prioritized loading** - visible items load first for instant feedback
- **Persistent size cache** - sizes are cached to `~/.cache/yeet/sizes.json` for faster subsequent scans
- **LRU cache eviction** - bounded memory usage (max 10,000 cached entries)

#### Sparse File Handling
- Fixed incorrect size reporting for sparse files (VM disk images, etc.)
- Now reports actual disk usage instead of apparent file size
- Correctly handles OrbStack, Docker, and other VM disk images

#### User Experience
- **Real-time UI updates** - sizes appear as they're calculated, no need to press keys
- **Page navigation** - Ctrl+U/D or Page Up/Down to move quickly through large lists
- **Go to top/bottom** - `g` and `G` keys
- **Select all/none** - `*` to select all visible, `u` to deselect all
- **Quit warning** - warns if you have items selected before quitting
- **Clean shutdown** - no more hanging on exit, all background processes are terminated

#### Code Quality
- Fixed critical bug: XcodeScanResults properties were misplaced in wrong class
- Fixed bug: "Open in Finder" now works correctly when filter is active
- Removed ~90 lines of dead/unused code
- Bounded history size (max 100 entries) to prevent memory leaks
- Proper cleanup of circular references

### Fixed
- Fixed 16 TB size display bug caused by sparse files (OrbStack VM images)
- Fixed UI not refreshing when background size calculation completes
- Fixed application hanging on exit due to running `du` processes
- Fixed quit warning never being displayed
- Fixed "Open in Finder" opening wrong item when filter is active
- Fixed `datetime.fromtimestamp()` called on already-datetime object

### Removed
- Removed size bar visualization (was not useful with large size disparities)
- Removed percentage column (same reason)

## [0.1.0] - 2024-12-XX

### Added
- Initial release
- Stale Projects Scanner
- Large File Scanner  
- System Cache Scanner (60+ cache locations)
- Cross-platform support (macOS, Linux, Windows)
- Interactive selection with keyboard navigation
