# Changelog for Elephant

## Release 16:
- Snippet View (change from View menu)

## Release 16:
- Moving attachments around the note (just drag the image/attachment to new position)
- Double-click opens image attachments with default app

## Release 15:
- Multiple note selection with moving, tagging, trashing
- Snappier note loading with large image attachments or pdfs
- Fixed opening file attachments on enex->markdown converted notes on windows
- json files (settings, shortcuts, ...) are written with indentation

## Release 14:
- Fixed HTML notes not always being scrollable

## Release 13:
- Show HTML files as read-only notes, uses WebKit for rendering. Use "Save Page As" on Chrome to save full webpages directly to an Elephant folder. Export as HTML from other apps to save a read-only copy in Elephant.
- Added Format - Style - Strikethrough
- Fixed changing font size when no selection
- Fix for opening attachment links after using https://github.com/zerobase/en... for enex -> markdown import.

## Release 12:
- Use Lucene for search indexing when over 2k notes (override with "useLucene=1/0" in settings). Upper note limit now in the zillions.
- New Tag - button

## Release 11:
- Remade notebook chooser for jumping/moving. Looks great.

## Release 10:
- Shortcuts support tags and saved searches. add "search:today" for a search shortcut, "search:tag:todo" for a tag.
- Small visual fixes

## Release 9:
- Improvements for syncing scenarios
- Some visual fixes for linux

## Release 8:
- Style commands work as expected with markdown
- Note card shows markdown rendering
- Fixed notebook refreshing on linux

## Release 7:
- Initial markdown support
- Fixed attachments 'drifting' in note text, sometimes adding extra whitespace

## Release 6:
- Inline display for PDFs, yay!
- Shortcuts survive note moving / renaming

## Release 5:
- Initial Tag view
- Fixed issues with multiple Elephant windows
- "defaultNotebook" setting in main settings to set def notebook (no UI yet)
- Now watching filesystem for changes and refreshing notebooks when a file is dropped on a notebook folder
- Now requires Java 1.7 or newer due to watched folders
- (Mac) Hit space to quicklook first file attachment when browsing notes

## Release 4:
- Search is indexed/optimized for about 10,000 notes
- Preserve text styles when copy-pasting
- Can add tags to notes and search by tags
- Search with "tag:cats" or "t:cats" to limit results by tag
- Search with "notebook:inbox" or "nb:inbox" to limit results by notebook name
- Note preview brushup
