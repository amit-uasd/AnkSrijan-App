# AnkSrijan (à¤…à¤‚à¤•à¤¸à¥ƒà¤œà¤¨) â€” Comprehensive User Guide (v1.0.0)

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/AnkSrijan-Logo-Dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/AnkSrijan-Logo-Light.png">
  <img alt="AnkSrijan Logo" src="docs/assets/AnkSrijan-Logo-Light.png" width="320">
</picture>

### **The Professional Screen Annotation, Digital Blackboard & Presentation Studio for Windows**

[â¬‡ï¸ Download v1.0.0 Installers & Portables](https://github.com/amit-uasd/AnkSrijan-App-App/releases/tag/v1.0.0) â€¢ [ðŸ“– Features Catalog](FEATURES_AND_CHANGELOG.md) â€¢ [ðŸ“¬ Feedback & Suggestions](FEEDBACK.md)

</div>

---

## ðŸ“‘ Table of Contents
1. [Introduction & First Launch Setup](#1-introduction--first-launch-setup)
2. [Interface Overview & Edge-Docked Toolbar](#2-interface-overview--edge-docked-toolbar)
3. [Inking Tools & Natural Handwriting Engine](#3-inking-tools--natural-handwriting-engine)
4. [Smart Pointer Mode (Click vs. Write)](#4-smart-pointer-mode-click-vs-write)
5. [Shapes, Lines & Calligraphy Gallery](#5-shapes-lines--calligraphy-gallery)
6. [Digital Whiteboard & Blackboard (Ruled & Grid Notebooks)](#6-digital-whiteboard--blackboard-ruled--grid-notebooks)
7. [Document & Presentation Importer (PDF & PPTX)](#7-document--presentation-importer-pdf--pptx)
8. [Screen & Area Recording with Audio Mix](#8-screen--area-recording-with-audio-mix)
9. [Color Palettes & Rotary Size HUD](#9-color-palettes--rotary-size-hud)
10. [Settings, Default Profile & Manual Backup](#10-settings-default-profile--manual-backup)
11. [Master Keyboard Shortcuts Reference](#11-master-keyboard-shortcuts-reference)
12. [Troubleshooting & FAQ](#12-troubleshooting--faq)

---

## 1. Introduction & First Launch Setup

AnkSrijan is engineered for educators, trainers, lecturers, video creators, and presenters who require an ultra-responsive, zero-latency canvas over any Windows application, presentation, or whiteboard surface.

### Downloading & Installing
- **Windows Installers**: Download `AnkSrijan-Setup-x64.exe` or `AnkSrijan-Setup-x86.exe` from the [GitHub Releases](https://github.com/amit-uasd/AnkSrijan-App-App/releases/tag/v1.0.0) page. Run the installer to automatically set up Start Menu shortcuts and user settings migration.
- **Portable Editions**: Download `AnkSrijan-Portable-x64.zip` or `AnkSrijan-Portable-x86.zip`, extract to any folder or USB stick, and launch `AnkSrijan.exe` directly without installation or admin privileges.

### First Launch Setup Dialog
When you launch AnkSrijan for the very first time (or after a fresh installation), you are greeted by the **First Launch Setup Dialog**:
- **Default Inking Colors**: Set your preferred default Pen and Highlighter colors.
- **Default Stroke Dimensions**: Choose your starting pen thickness, highlighter height, and eraser diameter.
- **Save as Permanent Default Profile**: Click **"Save as Default Settings"** to lock in your baseline. AnkSrijan will remember these choices on every launch and preserve them across future upgrades.

---

## 2. Interface Overview & Edge-Docked Toolbar

AnkSrijan operates as an unobtrusive vertical floating rail that sits on top of your desktop or active application.

```
 +-------------------------+
 | [Logo] AnkSrijan Drag   |
 +-------------------------+
 | [V] Pointer Tool        |
 | [P] Pen Tool            |
 | [H] Highlighter Tool    |
 | [E] Eraser Tool         |
 | [T] Text Annotation     |
 | [S] Shapes / Lines      |
 | [B] White/Black Boards  |
 | [O] Open Document       |
 | [R] Record Screen (MP4) |
 | [C] Capture Area (Img)  |
 +-------------------------+
 | [O] [O] [O] [O] Colors  |  <-- Quick Access Swatches
 +-------------------------+
 | [Z] Undo   [Y] Redo     |
 | [X] Clear All           |
 | [M] More / Settings     |
 | [â€”] Collapse / Auto-Hide|
 +-------------------------+
```

### Toolbar Docking & Repositioning
- **Move Toolbar**: Click and hold the top AnkSrijan logo handle to drag the toolbar anywhere on any connected monitor.
- **Auto-Snap to Screen Edges**: Dragging the toolbar close to the left or right screen boundary snaps it cleanly into docked mode.
- **Collapse to Badge**: Click the bottom collapse button (or press `Ctrl+Shift+H`) to collapse the toolbar into an unobtrusive floating badge.
- **Auto-Hide Menu Option**: When enabled in Settings, the toolbar automatically hides when you start drawing on the canvas, reappearing when you bring your cursor back to the screen margin.

---

## 3. Inking Tools & Natural Handwriting Engine

AnkSrijan features an **Edge-Grade Natural Handwriting Inking Ribbon** inspired by the fluid dynamics of fountain pens and modern browser writing tools:

### Pen (`Alt+P`)
- **Default 2px Nib Thickness**: Ships with a crisp, optimal 2-pixel default stroke width for clear handwriting and fine annotations.
- **Variable-Width Ribbon**: Stroke thickness dynamically responds to writing speed, velocity acceleration, and stroke curvature. Writing fast produces delicate, fluid lines; slowing down produces confident, bold downstrokes.
- **Solid High-Pigment Pigmentation**: Ink is rendered with rich, solid, vibrant opacity without faded borders or washed-out fills.
- **Centripetal Spline Smoothing**: Eliminates jagged corners, jitter, and stair-stepping, ensuring your handwritten notes match your real-world handwriting.
- **25% Reduced Pen Cursor Symbol**: Features an ergonomically scaled-down pencil symbol (24px, 25% reduction) with high-contrast halo and precise tip hotspot.
- **Context-Sensitive Nib Cursor**: The cursor automatically switches to the standard arrow mouse pointer whenever the nib hovers over interactive or clickable UI elements (buttons, links, menus, taskbar items), and instantly restores the pen cursor over drawable areas with zero flicker.

### Highlighter (`Alt+H`)
- Luminous, semi-transparent strokes using a true multiplier blend mode.
- Highlights text cleanly without obscuring underlying words or black slide backgrounds.

### Fading Ink (`Alt+F`)
- Ideal for live demonstrations, pointing, and webinars. Annotations automatically dissolve and disappear after a customizable duration (1 to 10 seconds).

### Eraser (`Alt+E`)
- **Stroke Eraser**: Tap any portion of a stroke to remove the whole line.
- **Point Eraser / Lasso (`Alt+L`)**: Precision erasing for detailed diagrams.

---

## 4. Smart Pointer Mode (Click vs. Write) & Context-Sensitive Cursor

AnkSrijan features an intelligent **Dual-State Pointer & Pen Engine** combined with **Context-Sensitive Hit Testing**:

```mermaid
flowchart TD
    A[Pen Nib Movement] --> B{Hovering Over Clickable Element?}
    B -- "Yes (Button / Link / Control)" --> C[Display Standard Mouse Pointer]
    B -- "No (Canvas / Background)" --> D[Display 24px Angled Pen Cursor]
    C --> E[Single / Double Click Passes Through Directly]
    D --> F[Press & Drag Draws Solid 2px Inking Ribbon]
```

- **Pass-Through Clicks**: When the Pen tool is selected, you can click buttons on your browser, advance PowerPoint slides, click links, or interact with underlying Windows apps without having to manually switch to the Pointer tool (`Alt+D`).
- **Context-Sensitive Switching**: Moving over buttons, links, caption controls, or interactive app regions automatically morphs the pen symbol into the familiar mouse pointer, signaling clickability.
- **Writing Over Elements**: As soon as you drag or sustain movement over any button or element, AnkSrijan recognizes your intention to write and immediately draws ink smoothly over the item.
- **Settings Toggle**: If you prefer strict traditional tablet separation (where Pen strictly inks and Pointer strictly clicks), open **Settings â†’ Pen & Pointer Behavior** and uncheck *"Allow Pen tool to act as pointer on clickable items"*.

---

## 5. Shapes, Lines & Calligraphy Gallery

Hovering over the **Shapes** icon on the toolbar opens the quick geometry flyout:
- **Straight Line & Ray**: Draw crisp lines at any angle (hold `Shift` for perfect 45Â°/90Â° snaps).
- **Arrow**: Automatic vector arrowhead pointing in your draw direction.
- **Rectangle & Square**: Clean geometric boxes for highlighting paragraphs or slides.
- **Ellipse & Circle**: Perfect bounds for diagramming.
- **Coordinate Axes (X-Y)**: Instant Cartesian axes for teaching math, physics, and economics.
- **Calligraphy Gallery**: Access ornate calligraphic nibs and stylized curves.

---

## 6. Digital Whiteboard & Blackboard (Ruled & Grid Notebooks)

Turn your screen into a boundless digital classroom in one click.

### Surfaces Available:
1. **Desktop Overlay**: Annotate directly on top of whatever is on your screens (browsers, IDEs, 3D software).
2. **Digital Whiteboard**: Crisp white lecture board.
3. **Digital Blackboard**: Traditional matte-black chalkboard surface designed to reduce eye strain.

### Background Notebook Textures:
- **Clean**: Pure distraction-free solid background.
- **Grid / Graph Paper**: Uniform mathematical coordinate grid for graphing and geometry.
- **Ruled Lines**: Notebook paper lines spaced for handwritten notes and language instruction.

*Press `Alt+F4` or click the upper-right 'X' to close the board and return to your desktop.*

---

## 7. Document & Presentation Importer (PDF & PPTX)

Present and annotate documents without messy screen-sharing setups:

### How to Import:
1. Click the **Document Importer** icon (or press `Ctrl+O`).
2. Select your file:
   - **PDF Documents** (`.pdf`)
   - **PowerPoint Presentations** (`.pptx`)
   - **Image Assets** (`.png`, `.jpg`, `.jpeg`, `.bmp`)
3. The document renders into a high-DPI fullscreen board.

### Presentation Controls:
- **Slide Navigation Rail**: Use the `< Previous` and `Next >` navigation buttons at the bottom of the screen (or left/right arrow keys) to change slides.
- **Individual Page Inking**: Every slide has its own independent annotation layer. When you advance to the next slide, your previous slide's annotations are preserved and will reappear when you return.

---

## 8. Screen & Area Recording with Audio Mix

Capture high-definition educational lectures and software demos directly into MP4 format.

### Recording Workflow:
1. Click the **Record Button** (red circle) or press `Ctrl+Shift+R`.
2. The **Recording Setup Window** appears:
   - **Capture Source**: Entire Screen, Custom Area Rectangle, or Active Board.
   - **Audio Recording**: Check *"Record Audio Commentary"*.
   - **Microphone Selection**: Choose your USB microphone, headset, or system audio loopback.
3. Click **"Start Recording"**. The toolbar timer displays elapsed duration.
4. Click the recording button again to stop and instantly save the finalized MP4 file to your `Videos\AnkSrijan` directory.

---

## 9. Color Palettes & Rotary Size HUD

### Color Selection:
- **4 Quick-Access Swatches**: Four high-frequency swatches (Red, Yellow, Green, Blue) sit permanently visible on the toolbar.
- **24-Color Expanded Palette**: Hover or click the palette button to select from 24 curated academic swatches (Teal, Cyan, Indigo, Purple, Orange, Magenta, Charcoal, White, etc.).
- **Windows RGB Palette**: Pick any custom color in the 24-bit spectrum.

### Rotary Size HUD:
- Selecting a tool displays a dynamic, real-time circular HUD showing the exact millimeter/pixel stroke width before you put pen to paper.
- Scroll your mouse wheel or use `[` and `]` to instantly grow or shrink stroke size on the fly.

---

## 10. Settings, Default Profile & Manual Backup

Access the configuration hub via **More (â€¢â€¢â€¢) â†’ Settings**.

```
+-----------------------------------------------------------+
| AnkSrijan Settings (v1.0.0)                               |
+-----------------------------------------------------------+
| [ General ]  [ Tools & Input ]  [ Hotkeys ]  [ Backup ]   |
|                                                           |
| * Toolbar Preferences:                                    |
|   [x] Auto-hide toolbar during inking                     |
|                                                           |
| * Pen & Pointer Behavior:                                 |
|   [x] Allow Pen tool to act as pointer on clickable items |
|                                                           |
| * Defaults & Profiles:                                    |
|   [ Save as Default Settings ]   [ Restore Default Profile]|
|                                                           |
| * Manual Backup:                                          |
|   [ Save Manual Backup ]         [ Restore Manual Backup ]|
+-----------------------------------------------------------+
```

### Preserving Settings Across Upgrades
- **Permanent Default Profile**: Set your custom tool preferences and click **"Save as Default Settings"**.
- **Manual Backup**: Click **"Save Manual Backup"** to save an encrypted binary snapshot of your shortcuts, colors, and layout.
- **Automatic Re-Load**: When you restart AnkSrijan or upgrade to a new version, AnkSrijan automatically reloads your saved profile without any manual intervention.

---

## 11. Master Keyboard Shortcuts Reference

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
| **Color Palettes** | Quick Swatches 1â€“4 | `Alt + 1` â€¦ `Alt + 4` | Direct selection of 4 quick rail swatches |
| | Palette Red | `Alt + 5` | Instant switch to solid Red |
| | Palette Yellow | `Alt + 6` | Instant switch to solid Yellow |
| | Palette Green | `Alt + 7` | Instant switch to solid Green |
| | Palette Blue | `Alt + 8` | Instant switch to solid Blue |
| | Palette Black | `Alt + 9` | Instant switch to solid Black |
| | Palette White | `Alt + 0` | Instant switch to solid White |
| **Sizing** | Increase Tool Size | `]` (or Mouse Wheel Up) | Increments nib/eraser thickness |
| | Decrease Tool Size | `[` (or Mouse Wheel Down) | Decrements nib/eraser thickness |

*All shortcuts are 100% collision-free, verified against system commands, and customizable in **Settings â†’ Hotkeys**.*

---

## 12. Troubleshooting & FAQ

#### Q1: My stylus strokes feel slightly delayed or laggy in other apps, how does AnkSrijan achieve zero latency?
> **Answer**: AnkSrijan bypasses WPF's internal RealTimeStylus/PenIMC sub-threads and binds directly to the high-speed Win32 message pump, matching standard mouse pointer hardware latency (0ms perceptible lag).

#### Q2: When I click a link while using the Pen, will it open?
> **Answer**: Yes! AnkSrijan's Smart Pointer engine recognizes single and double-clicks as click-through interactions. If you click a link or button, it clicks through. If you press and drag, it writes solid ink.

#### Q3: Where are my screen recordings saved?
> **Answer**: Finalized MP4 recordings are automatically placed in your user profile at `C:\Users\<YourUser>\Videos\AnkSrijan\`.

#### Q4: How do I backup my configuration before upgrading?
> **Answer**: Open **Settings**, click **"Save as Default Settings"** and **"Save Manual Backup"**. When the new installer is run, it detects and preserves this file automatically.

