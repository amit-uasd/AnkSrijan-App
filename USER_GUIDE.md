# AnkSrijan (अंकसृजन) — Comprehensive User Guide (v1.0.0)

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/AnkSrijan-Logo-Dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/AnkSrijan-Logo-Light.png">
  <img alt="AnkSrijan Logo" src="docs/assets/AnkSrijan-Logo-Light.png" width="320">
</picture>

### **The Professional Screen Annotation, Digital Blackboard & Presentation Studio for Windows**

[⬇️ Download v1.0.0 Installers & Portables](https://github.com/amit-uasd/AnkSrijan-App-App/releases/tag/v1.0.0) • [📖 Features Catalog](FEATURES_AND_CHANGELOG.md) • [📬 Feedback & Suggestions](FEEDBACK.md)

</div>

---

## 📑 Table of Contents
1. [Introduction & First Launch Setup](#1-introduction--first-launch-setup)
2. [Interface Overview, Edge-Docked Rail & Other Features](#2-interface-overview-edge-docked-rail--other-features)
3. [Inking Tools & Natural Handwriting Engine](#3-inking-tools--natural-handwriting-engine)
4. [Smart Pointer Mode (Click vs. Write)](#4-smart-pointer-mode-click-vs-write--context-sensitive-cursor)
5. [Shapes, Lines & Calligraphy Gallery](#5-shapes-lines--calligraphy-gallery)
6. [Digital Whiteboard & Blackboard (Ruled & Grid Notebooks)](#6-digital-whiteboard--blackboard-ruled--grid-notebooks)
7. [Document & Presentation Importer (PDF & PPTX)](#7-document--presentation-importer-pdf--pptx)
8. [Screen & Area Recording with Audio Mix](#8-screen--area-recording-with-audio-mix)
9. [Color Palettes, Stroke Sizing & Classroom Utilities](#9-color-palettes-stroke-sizing--classroom-utilities)
10. [Settings, Tool Arrangement, Default Profile & Manual Backup](#10-settings-tool-arrangement-default-profile--manual-backup)
11. [Master Keyboard Shortcuts Reference](#11-master-keyboard-shortcuts-reference)
12. [Troubleshooting & FAQ](#12-troubleshooting--faq)

---

## 1. Introduction & First Launch Setup

AnkSrijan is engineered for educators, trainers, lecturers, video creators, and presenters who require an ultra-responsive, zero-latency canvas over any Windows application, presentation, or whiteboard surface.

### Downloading & Installing
- **Windows Installers**: Download `AnkSrijan-Setup-x64.exe` or `AnkSrijan-Setup-x86.exe` from the [GitHub Releases](https://github.com/amit-uasd/AnkSrijan-App-App/releases/tag/v1.0.0) page. Run the installer to set up Start Menu shortcuts and preserve existing user settings automatically.
- **Portable Editions**: Download `AnkSrijan-Portable-x64.zip` or `AnkSrijan-Portable-x86.zip`, extract to any folder or USB drive, and launch `AnkSrijan.exe` directly without installation or administrator privileges.

### First Launch Setup Dialog
When you launch AnkSrijan for the first time (or after a fresh installation), the **Welcome to AnkSrijan** setup dialog guides you through saving a permanent baseline profile:
- **Toolbar Style & Placement**: Choose between the compact **Edge-Docked Bar** (Bottom, Right, Top, or Left screen edge) or the **Classic Floating Toolbar**.
- **Default Writing & Pen Settings**: Pick your preferred starting Pen nib size (default **2 px**) and default ink color.
- **Appearance & Board Theme**: Select Light/Dark theme and your starting Whiteboard/Blackboard texture.
- **Save as My Default Settings**: Click **"✓ Save as My Default Settings"** to lock in your baseline across future launches and version upgrades.

<div align="center">
  <img src="docs/assets/screenshots/01-first-launch-setup.png" alt="AnkSrijan First Launch Setup Dialog allowing users to save default pen color, nib size, and toolbar layout" width="600"/>
</div>

---

## 2. Interface Overview, Edge-Docked Rail & Other Features

AnkSrijan keeps only your primary writing, editing, board, and color controls directly on screen, while housing secondary utilities cleanly inside **More (`⋯`) → ✨ Other Features**.

<div align="center">
  <img src="docs/assets/screenshots/02-toolbar-edge-docked.png" alt="AnkSrijan bottom edge-docked toolbar displaying core inking tools, quick color swatches, and the elevated active Pen tool" width="860"/>
</div>

- **Active Tool Directional Pop-Out**: Selecting an active tool subtly elevates it outward toward the workspace (upward on Bottom edge, downward on Top edge, rightward on Left edge, leftward on Right edge) while sibling icons stay aligned in place.
- **Core On-Screen Tools**: Pointer (`Alt+D`), Select (`Alt+V`), Pen / Ink Subtools (`Alt+P`), Shapes & Table (`Alt+I`/`Alt+A`), Undo (`Alt+Z`), Redo (`Alt+Y`), Clear Annotations (`Alt+C`), Digital Boards (`Alt+W`/`Alt+B`), Ink Color Palette, 4 Quick Color Swatches (`Alt+1`–`Alt+4`), Stroke Size dot, and More/Settings (`⋯`).

### Classic Floating Mode & ✨ Other Features Menu
Prefer a compact vertical movable rail, or want quick access to advanced tools? Switch to **Classic Floating Toolbar** (via `⋯ → Toolbar Mode` or Settings) and click **`⋯`** to open **Main Menu → ✨ Other Features**:

<div align="center">
  <img src="docs/assets/screenshots/03-toolbar-classic-and-more.png" alt="AnkSrijan vertical floating toolbar alongside the expanded More and Other Features menu" width="620"/>
</div>

Inside **✨ Other Features**, you can launch **Calligraphy Studio**, **Calligraphy Styles Gallery**, **Area Screenshot** (`Alt+S`), **Start / Stop Screen Recording** (`Alt+R`), **Digital & Analog Timers**, **Copy Annotations (JSON)**, **Collapse to Floating Badge** (`Alt+M`), or **Minimize to System Tray** (`Alt+N`).

### Toolbar Docking, Classic Mode & Auto-Hide
- **Drag & Move**: Grab the AnkSrijan logo drag handle (Classic Mode) or open **Settings → Appearance and layout** to anchor the toolbar to **Bottom**, **Top**, **Left**, or **Right** screen edges.
- **Classic Mode Stays Classic**: Dragging Classic Mode near a screen edge repositions it cleanly without automatically switching into Auto-Hide Edge Mode.
- **Optional Auto-Hide**: Enable **"Auto-hide menu when idle"** in Settings only if you want the edge drawer to retract automatically into a compact tab (`Alt+M` toggles collapse/restore anytime).

---

## 3. Inking Tools & Natural Handwriting Engine

AnkSrijan couples an **Edge-Grade Natural Handwriting Inking Ribbon** with a **Zero-Latency Win32 Digitizer Pipeline** so digital ink flows smoothly like a real pen without stroke fading or lag.

<div align="center">
  <img src="docs/assets/screenshots/05-ink-canvas-showcase.png" alt="Crisp 2px natural handwriting strokes, translucent highlighter marks, vector arrow, callout box, and rich text rendered by AnkSrijan InkSurface" width="800"/>
</div>

### Pen (`Alt+P`)
- **Optimal 2px Default Nib**: Ships with a crisp 2-pixel default width for natural note-taking and legible math/science writing (customizable anytime and preserved across upgrades).
- **Variable-Width Ribbon**: Uses velocity vectors and centripetal Catmull-Rom spline smoothing to taper strokes smoothly without jagged corners.
- **Solid High-Pigment Color**: Strokes render at full solid opacity without washed-out edges.
- **25% Compact Ergonomic Pen Cursor**: Uses a refined 24px angled pencil symbol with high-contrast halo aligned accurately at the writing tip.

### Highlighter (`Alt+H`)
- Luminous semi-transparent strokes with multiply blending so underlying text, formulas, and slide content stay crisp and readable.

### Fading Pen (`Alt+F`)
- Ideal for live webinars and attention cues—strokes fade out automatically after a configurable duration (default 30 seconds).

### Eraser (`Alt+E`) & Lasso Select (`Alt+L`)
- Tap any ink stroke to erase it cleanly, or press `Alt+L` / `Alt+V` to circle/lasso multiple objects and move, scale, or delete them together.

---

## 4. Smart Pointer Mode (Click vs. Write) & Context-Sensitive Cursor

AnkSrijan's **Context-Sensitive Pen Engine** lets you seamlessly interact with live applications without constantly switching tools:

```mermaid
flowchart TD
    A[Pen Nib Movement] --> B{Hovering Over Clickable Element?}
    B -- "Yes (Button / Link / Control)" --> C[Switch Cursor to Standard Mouse Pointer]
    B -- "No (Canvas / Drawable Area)" --> D[Restore 24px Ergonomic Pen Cursor]
    C --> E[Single / Double Click Passes Through Directly]
    D --> F[Press & Drag Draws Solid 2px Inking Ribbon]
```

- **Automatic Icon Synchronization**: Hovering over clickable buttons, links, menus, or controls switches the cursor to the standard mouse pointer; leaving the element immediately restores the pen cursor with zero stale hover states or flickering.
- **Click vs. Write Balance**: Click cleanly to press buttons or advance slides while Pen mode is active; press and drag across any region to write directly on top of it.
- **Configurable Preference**: Uncheck **"Allow Pen tool to act as pointer on clickable items"** in Settings if you prefer strict manual tool switching (`Alt+D` for Pointer, `Alt+P` for Pen).

---

## 5. Shapes, Lines & Calligraphy Gallery

Hover or click the **Shapes** button on the rail to draw clean lines (`Alt+I`), arrows (`Alt+A`), double arrows, rectangles (`Alt+K`), ellipses (`Alt+O`), triangles, stars, coordinate axes (`X-Y`), 3D geometry solids, and resizable tables (`Alt` / `Shift` snap angles cleanly).

Open **More (`⋯`) → ✨ Other Features → 🎨 Calligraphy Styles Gallery…** to browse, preview, and compare **20 physical calligraphy instruments** (Fountain, Broad, Flex, Dip, Brush, and Special nibs):

<div align="center">
  <img src="docs/assets/screenshots/06-calligraphy-gallery.png" alt="AnkSrijan Calligraphy Gallery featuring chisel, broad-edge, dual-line, and pointed-nib instruments with live comparison" width="840"/>
</div>

---

## 6. Digital Whiteboard & Blackboard (Ruled & Grid Notebooks)

Switch instantly between your live desktop overlay and dedicated high-contrast teaching boards:
- **Whiteboard (`Alt+W`)**: Clean white studio canvas, Ruled Notebook lines, Math Grid, or Dot Grid.
- **Blackboard (`Alt+B`)**: Realistic matte slate chalkboard & greenboard textures engineered for long lecture sessions.
- **Multi-Page & 9:16 Reels Support**: Add unlimited pages, jump via thumbnail drawer (`◀ Prev / Next ▶`), zoom (`100%+`), or enable 9:16 portrait guides for YouTube Shorts / Instagram Reels lessons.
- **Return to Desktop (`Alt+J`)**: Instantly return to desktop overlay without losing board annotations.

<div align="center">
  <img src="docs/assets/screenshots/07-digital-blackboard-grid.png" alt="AnkSrijan matte digital blackboard with coordinate axes, geometry sketches, yellow chalk annotations, and slide navigation bar" width="820"/>
</div>

---

## 7. Document & Presentation Importer (PDF & PPTX)

Present and annotate slides directly inside AnkSrijan's multi-page board engine:
1. Open the **Board Menu** on the toolbar (or inside Board Controls) and select **Import PDF / PPTX / Image**.
2. Choose a `.pdf`, `.pptx`, or image file (`.png`, `.jpg`, `.bmp`).
3. Navigate slides with `◀ Prev` and `Next ▶` — every slide preserves its own independent annotation layer when moving back and forth.

---

## 8. Screen & Area Recording with Audio Mix

Record tutorials, lectures, and software walkthroughs straight to MP4 using Windows Media Foundation hardware acceleration:
1. Open **More (`⋯`) → ✨ Other Features → 🔴 Start / Stop Screen Recording** or press **`Alt + R`**.
2. In **Screen Recording Setup**, choose your **Recording Area** (Full screen desktop, Board area, or 9:16 Reels crop), select a **Video Quality Preset** (`1080p 30fps`, `1080p 60fps`, or `720p 24fps`), check **"Record audio too"**, and select your microphone device.
3. Click **Start recording**; press **`Alt + U`** to pause/resume and **`Alt + Q`** to stop and save the MP4 into `Videos\AnkSrijan\`.

<div align="center">
  <img src="docs/assets/screenshots/12-recording-setup.png" alt="AnkSrijan Recording Setup window with screen or board target selector, FPS quality presets, and microphone audio mix" width="460"/>
</div>

---

## 9. Color Palettes, Stroke Sizing & Classroom Utilities

### Color Swatches, 24-Color Palette & Live Stroke Slider
- **4 Quick-Access Swatches** (`Alt+1`–`Alt+4`): Immediately visible directly on the core toolbar rail in every docking mode.
- **24-Color Expanded Palette & Custom RGB**: Click the color indicator button to choose from 24 academic colors or open the full Windows custom color picker.
- **Live Stroke Size**: Click the **Size Dot** (or scroll the mouse wheel / press `[` and `]`) to fine-tune nib thickness.

<div align="center">
  <img src="docs/assets/screenshots/04-color-palette-and-size.png" alt="AnkSrijan quick color swatches, 24-color expanded palette with custom RGB picker, and live stroke thickness slider" width="380"/>
</div>

### Classroom Timers & Custom Rotation Angle
Access **Digital Clock & Timer**, **Analog Clock & Timer** (via `⋯ → ✨ Other Features`), and the **Set Rotation Angle** tool for precise shape/line orientation (`0°`–`360°` presets & fine degree steps):

<div align="center">
  <img src="docs/assets/screenshots/13-classroom-utilities.png" alt="AnkSrijan Digital Countdown Timer, Analog Clock Mode, and Precision Protractor Angle Dialog" width="820"/>
</div>

---

## 10. Settings, Tool Arrangement, Default Profile & Manual Backup

Open **Settings** anytime via **`⋯ → Settings…`** or **`Alt + G`**.

### Appearance, Edge Docking, Auto-Hide & Broadcast Ticker
Control Day/Night/Auto themes, Edge-Docked vs. Classic Floating style, idle Auto-Hide toggle, Pen-as-Pointer behavior, Fading Ink duration, and optional Broadcast ticker text:

<div align="center">
  <img src="docs/assets/screenshots/08-settings-general-appearance.png" alt="AnkSrijan Settings dialog showing theme selection, toolbar edge-docking, auto-hide toggle, and Pen-as-Pointer configuration" width="760"/>
</div>

### Grouped Tool Arrangement & Live Toolbar Preview
Filter tools by category (*Inking & Pointer*, *Shapes & Annotation*, *Canvases & History*, *Media & Utilities*, *Controls & Rail*), toggle visibility checkboxes, drag grips (`⋮⋮`) or click `▲`/`▼` to reorder icons, watch the **Live Toolbar Preview** update immediately, or click **Reset to defaults** anytime:

<div align="center">
  <img src="docs/assets/screenshots/09-settings-tool-arrangement.png" alt="AnkSrijan redesigned Tool Arrangement settings with categorized tool groups, visibility toggles, drag reordering, and live preview" width="760"/>
</div>

### Permanent Default Profile & Manual Backup
- **★ Save as Default Settings**: Writes your permanent default profile across both `LocalAppData\AnkSrijan` and `Documents\AnkSrijan`, preserving your defaults across restarts, PC reboots, and future upgrades.
- **💾 Save Manual Backup / Restore Manual Backup**: Save or restore an encrypted snapshot of all settings, colors, tool layout, and hotkeys.

<div align="center">
  <img src="docs/assets/screenshots/11-settings-backup-defaults.png" alt="AnkSrijan permanent default profile and manual backup restoration section preserving settings across restarts and upgrades" width="760"/>
</div>

---

## 11. Master Keyboard Shortcuts Reference

Configure or customize every keyboard and tablet stylus shortcut visually inside **Settings → Keyboard & Tablet Shortcuts** (`Alt + G`):

<div align="center">
  <img src="docs/assets/screenshots/10-settings-hotkeys.png" alt="AnkSrijan collision-free keyboard shortcuts table using the standardized Alt+Letter and Alt+Number format" width="740"/>
</div>

<!-- AUTO-SYNC:SHORTCUTS-START -->
| Category | Action | Standardized Shortcut | Description |
|:---|:---|:---:|:---|
| **Tools** | Pen Tool | `Alt + P` | Velocity-tapered inking ribbon (default 2px) |
| | Eraser Tool | `Alt + E` | Stroke & point erasing |
| | Highlighter Tool | `Alt + H` | Semi-transparent highlight strokes |
| | Pointer Tool | `Alt + D` | Desktop pass-through mouse interaction |
| | Select / Move Tool | `Alt + V` | Direct object selection and repositioning |
| | Text Annotation Tool | `Alt + T` | Click to place rich typography textboxes |
| | Fading Pen | `Alt + F` | Self-dissolving temporary demonstration ink |
| | Lasso Tool | `Alt + L` | Boundary-based multi-stroke selection |
| **Shapes** | Arrow Shape | `Alt + A` | Vector arrow with directional head |
| | Line Shape | `Alt + I` | Straight vector line |
| | Rectangle Shape | `Alt + K` | Geometric bounding box |
| | Ellipse Shape | `Alt + O` | Geometric ellipse or circle |
| **Canvases** | Whiteboard Canvas | `Alt + W` | Clean, grid, or ruled white lecture board |
| | Blackboard Canvas | `Alt + B` | Clean, grid, or ruled dark lecture chalkboard |
| | Return to Desktop | `Alt + J` | Minimizes board overlay back to live desktop |
| **Actions** | Undo Stroke | `Alt + Z` | Undoes most recent inking action |
| | Redo Stroke | `Alt + Y` | Re-applies previously undone action |
| | Clear All Annotations | `Alt + C` | Clears all annotations on current slide/screen |
| | Capture Area Screenshot | `Alt + S` | Snips rectangle region directly to clipboard |
| | Toggle Floating Toolbar | `Alt + M` | Hides or restores floating toolbar menu |
| | Open Settings Dialog | `Alt + G` | Opens preferences, defaults, and backup center |
| | Start Screen Recording | `Alt + R` | Begins hardware-accelerated MP4 recording |
| | Pause / Resume Recording | `Alt + U` | Toggles active recording pause state |
| | Stop Screen Recording | `Alt + Q` | Ends recording session and opens MP4 location |
| | Minimize to Tray | `Alt + N` | Stashes toolbar to Windows notification tray |
| | Exit Application | `Alt + X` | Cleanly exits application |
| **Color Palettes** | Quick Swatches 1–4 | `Alt + 1` … `Alt + 4` | Direct selection of 4 quick rail swatches |
| | Palette Red | `Alt + 5` | Instant switch to solid Red |
| | Palette Yellow | `Alt + 6` | Instant switch to solid Yellow |
| | Palette Green | `Alt + 7` | Instant switch to solid Green |
| | Palette Blue | `Alt + 8` | Instant switch to solid Blue |
| | Palette Black | `Alt + 9` | Instant switch to solid Black |
| | Palette White | `Alt + 0` | Instant switch to solid White |
| **Sizing** | Increase Tool Size | `]` (or Mouse Wheel Up) | Increments nib/eraser thickness |
| | Decrease Tool Size | `[` (or Mouse Wheel Down) | Decrements nib/eraser thickness |
<!-- AUTO-SYNC:SHORTCUTS-END -->

*All shortcuts are 100% collision-free, verified against system commands, and customizable in **Settings → Keyboard & Tablet Shortcuts**.*

---

## 12. Troubleshooting & FAQ

#### Q1: My stylus strokes feel slightly delayed or laggy in other apps, how does AnkSrijan achieve zero latency?
> **Answer**: AnkSrijan bypasses WPF's internal RealTimeStylus/PenIMC sub-threads and binds directly to the high-speed Win32 message pump, matching standard mouse pointer hardware latency (0ms perceptible lag).

#### Q2: When I click a link while using the Pen, will it open?
> **Answer**: Yes! AnkSrijan's Smart Pointer engine switches to the mouse pointer over clickable controls and passes single/double-clicks through. Pressing and dragging draws solid ink cleanly over them.

#### Q3: Where are my screen recordings saved?
> **Answer**: Finalized MP4 recordings are automatically placed in your user profile at `C:\Users\<YourUser>\Videos\AnkSrijan\`.

#### Q4: How do I keep my default settings safe across updates?
> **Answer**: Open **Settings** (`Alt + G`), set your preferred tools/sizes/colors, and click **"★ Save as Default Settings"** (or **"💾 Save Manual Backup"**). AnkSrijan stores versioned backups outside the installation folder and automatically preserves and reloads them across restarts, reboots, and upgrades.
