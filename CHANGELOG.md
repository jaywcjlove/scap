<p align="right">
  <a href="./CHANGELOG.zh.md">中文</a>
</p>
<!--rehype:style=float: right; bottom: -36px; position: relative;-->

Changelog
===

<a target="_blank" href="https://jaywcjlove.github.io/maslink/?id=6758053530" title="Scap for macOS">
<img alt="Scap AppStore" src="https://jaywcjlove.github.io/sb/download/macos.svg" height="51">
</a>

## [v1.17.0](https://github.com/jaywcjlove/scap/releases/tag/v1.17.0)

1. feat: add a middle handle so arrows can be bent into curves. 
2. feat: add large-head and long-shaft arrow styles, defaulting to large-head. 
3. fix: freeze the desktop before showing the screenshot overlay. 
4. fix: prevent canvas jump when panning after wheel zoom.

## [v1.16.0](https://github.com/jaywcjlove/scap/releases/tag/v1.16.0)

1. feat: support color configuration for QR code.
2. feat: add barcode recognition for screenshots.
3. fix: resolve warnings and compatibility issues.
4. refactor: replace deprecated CGWindowListCreateImage with ScreenCaptureKit.

## [v1.15.0](https://github.com/jaywcjlove/scap/releases/tag/v1.15.0)

1. feat: support custom hotkey for Extract Screenshot Watermark in settings. 
2. feat: add frequency-domain digital blind watermark. 
3. feat: support webp image format for load from clipboard. 
4. fix: fix image saving failure issue.

## [v1.14.0](https://github.com/jaywcjlove/scap/releases/tag/v1.14.0)

1. feat: add color fill support for circles and rectangles. 
2. fix: fix issue where setting color for selected shapes does not work. 
3. perf: optimize performance of screen cropping selection. 

## [v1.13.0](https://github.com/jaywcjlove/scap/releases/tag/v1.13.0)

1. feat: add smooth corner radius setting.
2. fix: fix text recognition failure in screenshots.

## [v1.12.0](https://github.com/jaywcjlove/scap/releases/tag/v1.12.0)

1. chore: update app icon.
2. fix: add permission prompt for background image display.
3. fix: Fix jitter on appearance of menu bar button icons.

## [v1.11.0](https://github.com/jaywcjlove/scap/releases/tag/v1.11.0)

1. fix: deselect shapes when switching between drawing tools
2. fix: fix screenshot OCR failing to recognize Chinese characters.
3. chore: Udpate AppIcon.  

## [v1.10.0](https://github.com/jaywcjlove/scap/releases/tag/v1.10.0)

1. feat: add common settings to status bar menu.
2. feat: add screenshot shadow settings.
3. fix: fix screenshot OCR slow loading, stuck and recognition failure.

## [v1.9.0](https://github.com/jaywcjlove/scap/releases/tag/v1.9.0)

1. feat: add marker pen icon.
2. feat: add marker pen tool.
3. fix: resolve shortcut display error.
4. fix: fix residual annotation when exiting screenshot mark with ESC

## [v1.8.0](https://github.com/jaywcjlove/scap/releases/tag/v1.8.0)

1. feat: Improve permission authorization prompts.
2. perf: Optimize canvas export process and improve performance.
3. fix: Fix selection resize handle covered by toolbar.
4. fix: fix status bar menu display issues.

## [v1.7.0](https://github.com/jaywcjlove/scap/releases/tag/v1.7.0)

1. refactor: optimize command menu. 
2. fix: fix incorrect toolbar position display. 
3. fix: restore screen-crop selection move and handle resize 

## [v1.6.0](https://github.com/jaywcjlove/scap/releases/tag/v1.6.0)

1. feat: enable in-selection annotation for quick screenshots
2. fix: explicitly show NSMenuItem symbol images on macOS 27+.

## [v1.5.0](https://github.com/jaywcjlove/scap/releases/tag/v1.5.0)

1. fix: ensure DrawingCanvas receives mouse hits when transparent.
2. fix: resolve Settings panel Swift concurrency isolation warnings.
3. fix: prevent crash when resetting zoom after panning.

## [v1.4.0](https://github.com/jaywcjlove/scap/releases/tag/v1.4.0)

1. feat: drop images onto the main editor windo
2. feat: support opening images via Finder Open With.
3. feat: add screen crop copy-to-clipboard and fix guide lines.
4. style: place drawing board above open-image in status menu.
5. style: drop redundant public on notification names.
6. perf: keep toolbar copy responsive with async export.
7. perf: load background thumbs without freezing settings 
8. perf: open editor from memory after capture
9. fix: composite screen and annotations on copy/save.

## [v1.3.0](https://github.com/jaywcjlove/scap/releases/tag/v1.3.0)

1. feat: Improved background image selection experience
2. feat: Enhanced screen capture selection controls
3. feat: Added Undo and Redo buttons to the toolbar
4. feat: Added custom background configuration and improved drawing performance
5. feat: Added customizable image shadow settings
6. feat: Added social badge appearance customization
7. feat: Added support for custom social badge sizing
8. feat: Added customizable feedback sound effects
9. fix: Fixed focus issues with multi-display screenshots and drawing panels
10. fix: Fixed an issue where the screenshot editor could be opened multiple times from the home screen capture entry
11. fix: Improved background image history management
12. fix: Refined screenshot interactions and settings presentation
13. refactor: Improved localization support and canvas gesture handling
14. refactor: Enhanced localization support for the drawing toolkit and optimized integration logic
15. refactor: Extracted the drawing panel into a standalone drawing toolkit

## [v1.2.0](https://github.com/jaywcjlove/scap/releases/tag/v1.2.0)

1. feat: add translation contribution links to help menus
2. feat: add German, Traditional Chinese and French language support
3. feat: move capture actions into the File menu
4. feat: add screenshot OCR and QR code recognition
5. perf: make OCR text results editable and refine preview window and shortcuts
6. fix: fix drawing board export background, canvas rendering and settings panel visibility

## [v1.1.0](https://github.com/jaywcjlove/scap/releases/tag/v1.1.0)

1. feat: add numeric display to size settings. 
2. feat: add text annotations.
3. feat: add Korean/Japanese language support.
4. feat: add status bar menu setting.
5. style: allow window to be resizable at runtime.
6. refactor: add custom notifications and improve screen capture handling.
7. fix: fix initialization and image clearing logic issues.
8. fix: fix text editing issue in selection mode.
9. fix: resolve intermittent image open failure.
10. fix: fix screenshot loading issue.
11. fix: fix overflow scrolling issue in settings panel.
12. fix: fix watermark settings showing by default when watermark is enabled.
13. fix: correct default mosaic value.
14. fix: fix shortcut display issue.

## [v1.0.0](https://github.com/jaywcjlove/scap/releases/tag/v1.0.0)