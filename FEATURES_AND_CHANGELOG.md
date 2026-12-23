# AnkSrijan (अंकसृजन) — Features Catalog & Changelog Ledger

> **Official Feature Endorsement & Release Tracking Document**  
> Current Production Baseline: **v1.0.0 (Stable)**  
> Last Compiled: November 2026

---

## 🌟 Endorsement of Present Features (Version 1.0.0 Stable)

AnkSrijan (अंकसृजन) v1.0.0 delivers a high-performance, offline-first digital screen annotation, teaching, and presentation platform engineered specifically for Windows educators, creators, and professionals.

### 1. Inking & Handwriting Engine
- **Edge-Grade Natural Handwriting Ribbon**: Variable stroke-width simulation dynamically adjusts ribbon thickness based on speed, curvature, and velocity vectors—reproducing the natural look and feel of fountain/ballpoint handwriting.
- **Ultra-Low Latency Digitizer Pipeline**: Bypasses WPF's high-latency RealTimeStylus/PenIMC queues, routing Win32 pointer messages directly with 0ms hardware response time.
- **Centripetal Catmull-Rom & Hermite Spline Smoothing**: Renders butter-smooth curves without geometric corner clipping or stair-stepping artifacts.
- **Solid High-Pigment Rendering**: Solid color opacity rendering eliminates washed-out or faded strokes while preserving sub-pixel anti-aliasing.
- **Tool Differentiation**:
  - **Pen**: Solid ink with dynamic velocity taper and custom pen-tip cursor.
  - **Highlighter**: Semi-transparent luminous highlighter with true multiply blending over dark and light text.
  - **Fading Ink**: Auto-expiring annotations that cleanly vanish after an adjustable duration (ideal for temporary highlighting).

### 2. Smart Pointer & Seamless Desktop Interaction
- **Dual-State Click vs. Write Balance**: The Pen tool intelligently allows single clicks and double clicks to pass through to underlying buttons, links, slides, and apps without switching to Pointer mode. Sustained movement immediately activates writing.
- **Smart Pointer Mode Toggle**: Configurable setting in **Settings → Tools & Input** to toggle pass-through pointer behavior on or off depending on user preference.
- **Hardware Pen Tablet Compatibility**: Works natively with Wacom, Huion, XP-Pen, Microsoft Surface Stylus, and standard mouse pointers.

### 3. Digital Blackboard, Whiteboard & Multi-Document Import
- **Instant Fullscreen Boards**: One-click Whiteboard and Blackboard surfaces supporting Alt+F4 and normal Windows controls.
- **Board Background Patterns**: Includes Clean, Grid / Graph Paper, and Ruled Lines (tiling geometry matching standard paper notebooks).
- **Multi-Document Presentation Importer**:
  - **PDF Import**: Multi-page rendering with high-DPI rasterization and slide navigation bar.
  - **PowerPoint (PPTX) Import**: Imports PowerPoint presentations cleanly without splitting composite slide elements.
  - **High-Resolution Images**: Direct PNG, JPEG, and BMP image import onto boards.
- **Slide Navigation Rail**: Left/right slide navigation bar to step through imported presentation pages with separate annotation layers per page.

### 4. Screen Recording & Multimedia Capture
- **Integrated MP4 Screen Recorder**: Hardware-accelerated desktop and board video recording powered by `ScreenRecorderLib` and Windows Media Foundation.
- **System & Microphone Audio Mix**: Independent audio capture switches to mix system output and microphone commentary into the MP4 file.
- **Custom Area & Board Recording**: Ability to record the primary desktop, custom bounding rectangle, or active whiteboard/blackboard.
- **Area Screenshot Tool**: Region capture tool that copies the selected screen slice directly to the Windows clipboard.

### 5. Toolbar, Palette & Quick HUD Controls
- **Compact Floating Rail**: Draggable vertical toolbar dockable to any screen edge.
- **Auto-Hide Toolbar Option**: Toggleable in Settings to automatically collapse the toolbar into an unobtrusive side pill during drawing or inactivity.
- **Rotary Tool Size HUD**: Real-time interactive rotary size indicator reflecting pen stroke, eraser diameter, and text point sizes.
- **Quick-Access Swatch Rail**: 4 immediate color swatches visible directly on the rail, expandable to 24 curated swatches + a full Windows RGB palette selector.
- **Color Palettes**: Red, Orange, Yellow, Green, Teal, Cyan, Blue, Indigo, Purple, Magenta, Black, and White.
- **Calligraphy & Shape Tools**: Line, Arrow, Rectangle, Ellipse, Star, and Coordinate axes.

### 6. Settings, Backup & Upgrade Persistence
- **Permanent Default Profile**: Set preferred default colors, stroke widths, eraser sizes, and audio preferences; saved defaults survive app reboots and software upgrades.
- **Manual Settings Backup & Restore**: One-click "Save Manual Backup" and "Restore Manual Backup" buttons in Settings for total configuration safety.
- **Automatic Configuration Reload**: Automatically discovers and restores user settings and profiles upon startup and after running new installer versions.
- **Clean Settings Page UI**: Streamlined settings interface without redundant or cluttering legacy buttons.

### 7. Dual Packaging & Deployment
- **Self-Contained Installer**: Inno Setup installers (`AnkSrijan-Setup-x64.exe` & `AnkSrijan-Setup-x86.exe`) with automatic uninstallation, desktop shortcuts, and settings migration.
- **Zero-Footprint Portable Zip**: Standalone portable packages (`AnkSrijan-Portable-x64.zip` & `AnkSrijan-Portable-x86.zip`) with bundled .bat clean-up script.

---

## 📋 Upcoming Feature Backlog & Ideas Queue

Use this section to record all new feature suggestions and enhancements requested by users. When a version release is prepared, completed items are transferred to the Changelog section below.

| ID | Feature Request | Category | Requested By / Date | Status | Notes / Design Spec |
|:---|:---|:---|:---|:---|:---|
| FR-01 | Shape recognition / auto-smoothing for hand-drawn circles and rectangles | Inking | User Community | Planned | Detect closed loops and convert to clean vectors when holding stylus still for 500ms. |
| FR-02 | Multi-monitor individual board assignment | Canvas | User Community | Planned | Allow pinning blackboard to Monitor 2 while keeping Monitor 1 interactive. |
| FR-03 | Export annotated PDF with vector stroke overlays | Export | User Community | Backlog | Flatten SkiaSharp annotations directly into imported PDF pages. |
| FR-04 | Custom Color Palette Presets (User-saved swatches) | UI | User Community | Backlog | Allow users to save custom 4-swatch quick-access rows. |
| FR-05 | Laser Pointer Tool with glowing trail and adjustable decay | Tools | User Community | Planned | High-visibility presentation pointer with glowing particle dissipation. |

---

## 🛠️ How to Compile New Releases & Update this Changelog

Whenever you introduce changes or bump the version number:
1. **Develop on a separate branch** (e.g. `feature/laser-pointer` or `develop`).
2. Verify all checks pass:
   ```powershell
   .\.dotnet-sdk\dotnet.exe run --project tests\AnkSrijan.Checks\AnkSrijan.Checks.csproj -c Release -p:Platform=x64
   ```
3. Update version strings:
   - `src/AnkSrijan.Desktop/AnkSrijan.Desktop.csproj` (`<Version>X.Y.Z</Version>`)
   - `src/AnkSrijan.Desktop/Services/SettingsStore.cs` (`CurrentAppVersion = "AnkSrijan X.Y.Z";`)
   - `Packaging/AnkSrijan.iss` and `Packaging/AnkSrijan-x86.iss` (`#define AppVersion "X.Y.Z"`)
4. Capture fresh UI screenshots and automatically synchronize `USER_GUIDE.md`, `README.md`, and the `website/` bundle:
   ```powershell
   powershell -ExecutionPolicy Bypass -File scripts\sync-docs-and-website.ps1
   ```
   *(Or run `powershell -ExecutionPolicy Bypass -File scripts\package-all.ps1 -SyncDocs` to build installers and sync docs/website assets together.)*
5. Move completed items from the **Upcoming Feature Backlog** into a new release entry in the **Changelog Ledger** below.
6. Create a new git release branch or tag:
   ```powershell
   git tag -a vX.Y.Z -m "Release version X.Y.Z"
   ```

---

## 📜 Version Changelog Ledger

### [v1.0.0] — 2026-11-21 (Production Release)
**Status**: Official Stable Release  
**Milestone Summary**:
- **Branding**: Full transition to official product identity: **AnkSrijan (अंकसृजन)**. Completely removed legacy ClearCanvas naming and files.
- **Handwriting Inking Engine**: Implemented natural variable-width handwriting ribbon engine with centripetal spline interpolation and solid high-pigment rendering.
- **Input Pipeline**: Zero-latency digitizer processing bypassing high-latency WPF Stylus logic.
- **Smart Pointer Mode**: Added dual-state click vs. write balance with settings toggle to allow button/link interaction while pen tool is active.
- **Toolbar & UI**:
  - Added Auto-Hide edge menu toggle in Settings.
  - Fixed Quick Access Color Palette display clipping in left/right docking modes.
  - Integrated custom pen icon cursor for writing precision.
  - Added Rotary Size HUD for active tool dimensions.
- **Board & Presentation**:
  - Fullscreen Digital Blackboard and Whiteboard with Grid and Ruled Line notebooks.
  - Multi-page PDF, PPTX composite presentation, and image file import with slide navigation.
- **Media & Recording**: Hardware-accelerated MP4 screen and area recorder with mixed audio commentary.
- **Configuration & Persistence**:
  - Non-destructive per-user settings persistence in `LocalAppData` and `Documents` (`SchemaVersion: 3`).
  - Active user customizations are 100% preserved across application restarts, re-installations, and consecutive updates without being overwritten by defaults or older backups.
  - Defaults applied only on true first launch or for genuinely missing keys.
- **Keyboard Shortcuts Standardization**:
  - Completely replaced legacy shortcuts with a consistent, collision-free **`Alt + Letter`** and **`Alt + Number`** system.
  - Fully synchronized across global event handlers, toolbar tooltips, menus, and hotkey configuration dialogs.
- **Precision Pen & Context-Sensitive Cursor**:
  - Set default pen nib thickness to exactly **2 pixels** for new users while respecting customized values.
  - Reduced pen cursor symbol dimensions by exactly **25%** (24px) with high-contrast halo and nib apex hotspot.
  - Implemented real-time context-sensitive cursor switching: morphs into standard mouse pointer over clickable UI elements (buttons, links, menus, taskbar) and restores pen cursor over drawing areas with zero flicker.
  - Fixed visual pen icon synchronization: immediately restores the pen cursor upon leaving interactive controls with zero lingering pointer state or cursor lag.
- **Application Brand Identity & Logo Modernization**:
  - Fully restored original authentic artwork (`AnkSrijanLogo.png`, 363 KB) and high-res icon (`AnkSrijan.ico`, 102 KB) across toolbar, collapsed badge, drawer handle, setup dialog, taskbar, and system tray.
  - Added new brand logo assets (`docs/assets/AnkSrijan-Logo.png`, `AnkSrijan-Logo-Light.png`, `AnkSrijan-Logo-Dark.png`) with clean alpha-transparency and theme-aware contrast.
  - Reduced GitHub/website logo display dimensions (constrained width `380px`) using adaptive HTML `<picture>` so it displays as an authentic, elegant brand logo rather than a stretched full-screen image.
  - Added build target copy rules ensuring original assets are bundled in both development and published production packages.
- **GitHub Release & Direct Downloads**:
  - Integrated one-click direct download badges and package tables into repository README and User Guide for 64-bit and 32-bit installers and portable editions.
- **Classic Mode Drag & Snapping Isolation**:
  - Strictly decoupled edge snapping from toolbar mode transitions; dragging in Classic Mode stays 100% in Classic Mode across all 4 screen edges and multi-monitor setups.
- **Settings Deduplication & Tool Arrangement Redesign**:
  - Removed redundant duplicate Calligraphy toggle, establishing Tool Arrangement as the single authoritative home while synchronizing `ShowCalligraphyOnToolbar`.
  - Professionally redesigned Tool Arrangement settings with 5 functional tool groups, drag-and-drop reordering, tool icon glyphs, status pills, and live real-time toolbar preview.
- **Packaging**: Dual 64-bit and 32-bit Inno Setup installers and portable ZIP packages.
