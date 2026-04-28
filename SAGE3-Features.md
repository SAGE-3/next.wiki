# SAGE3 Features

SAGE3 is a real-time collaborative platform built for teams working with data, code, and media — whether side-by-side on a shared display wall or distributed across the globe. This page describes the core features of the platform.

> For a full catalog of individual applications, see the [Applications](Applications) page.

---

## Workspace Model: Servers, Rooms, and Boards

SAGE3 organizes work into a three-level hierarchy.

**Server** → **Room** → **Board**

- A **Server** is a SAGE3 installation. You can connect to public SAGE3 servers (Chicago, Hawaii, JetSage) or self-host your own.
- A **Room** is a shared workspace within a server. Rooms have their own asset library — files uploaded in a room are accessible to all boards in that room. Rooms can be public or private (PIN-protected).
- A **Board** is an infinite canvas within a room where all the collaboration happens. Multiple boards can exist per room.

<p align="center">
<img width="400" alt="Rooms" src="images/features/features_server_room_board_hierarchy_1.jpeg">
<img width="400" alt="Boards" src="images/features/features_server_room_board_hierarchy_2.jpeg">
</p>

<p align="center">
<img width="400" alt="Login" src="images/features/features_server_room_board_hierarchy_3.jpeg">
<img width="400" alt="Room with boards" src="images/features/features_server_room_board_hierarchy_4.jpeg">
</p>

---

## The Board: Infinite Canvas

The board is the main workspace. It is an infinite, zoomable canvas where applications (windows) can be placed, moved, resized, and arranged freely. Every change is synchronized in real time across all connected users.

**Navigation:**
- **Pan:** Left-click and drag on the board background, or use the arrow keys.
- **Zoom:** Mouse wheel or two-finger trackpad scroll. Use `Spacebar + mouse wheel` when an app fills the screen.
- **Zoom to fit all apps:** Click "Show All Apps" in the Navigation panel.
- **Zoom to a specific app:** Select the app and press `Z`.

---

## Applications

Applications are the core content units on a board. Each application is a resizable, repositionable window with its own synchronized state. All users on the board see the same state in real time.

**Every application has a default toolbar** with Zoom to App, Duplicate, and Close buttons. Most apps have additional controls in their toolbar that appear when the app is selected.

Applications are organized into categories:

| Category | Apps |
|---|---|
| **Viewers** | ImageViewer, PDFViewer, VideoViewer, DeepZoomImage, CSVViewer |
| **Editors** | Stickie, Notepad, CodeEditor, Drawing |
| **Maps** | Map |
| **Visualization** | VegaLite, EChartsViewer |
| **Code & Data Science** | SageCell |
| **Web** | Webview, WebpageLink, CoBrowser |
| **Collaboration** | Chat, Poll, Screenshare, Timer, Clock |
| **Links** | AssetLink, BoardLink |
| **Other** | Calculator |

<p align="center">
<img width="110" src="images/features/features_applications_supported_1.jpeg">
<img width="270" src="images/features/features_applications_supported_2.jpeg">
<img width="240" src="images/features/features_applications_supported_3.jpeg">
<img width="180" src="images/features/features_applications_supported_4.jpeg">
<img width="80" src="images/features/features_applications_supported_5.jpeg">
<img width="265" src="images/features/features_applications_supported_6.jpeg">
</p>

**Opening applications:**
- Click an application name in the Applications panel to open it at the center of your view.
- Click and drag an application name to place it at a specific location.
- Drag and drop a file from your desktop or from the Asset panel to open it with the appropriate viewer.
- Paste a URL onto the board to create a WebpageLink or Webview.
- Paste text onto the board to create a Stickie note.

**File-to-app associations** (automatic on upload or drop):
| File Type | App Opened |
|---|---|
| `.jpg`, `.png`, `.gif`, `.webp` | ImageViewer |
| Large images (processed to DeepZoom) | DeepZoomImage |
| `.pdf` | PDFViewer |
| `.mp4`, `.mov`, `.webm` | VideoViewer |
| `.csv` | CSVViewer |
| `.md` | Stickie |
| `.url` | WebpageLink |
| Unsupported file types | AssetLink |

---

## Window and Application Manipulation

**Moving and resizing:**
- Drag any unselected app to move it. Apps in focus (selected, teal outline) show their toolbar and must be deselected first to move.
- Resize by dragging the edges or corners of an app window.
- Deselect an app by clicking the board background or pressing `ESC`.

**Multi-select (Lasso):**
- `Shift + drag` on the board background draws a lasso selection rectangle.
- Selected apps can be moved as a group, duplicated, duplicated to another board in the same room, or closed all at once.

<p align="center">
<img width="300" src="images/features/features_window_and_application_manipulation.jpeg">
</p>

---

## Real-Time Collaboration

All board state — application positions, sizes, content — is synchronized across all connected users instantly via WebSocket subscriptions.

**Presence:**
- Every user's cursor position is visible to all other users on the board in real time.
- Each user has a unique color that identifies their cursor and their avatar in the Users panel.
- **Wall users** (users connected to a shared display wall) show a bounding box representing their viewport, helping remote users understand what is visible on the wall.

**Follow mode:**
- In the Users panel, click any user's avatar and select **Follow** to continuously mirror their view and zoom level. Useful for presentations and guided tours.

**User types:**
- **Client** — standard laptop/desktop user (circle avatar).
- **Wall** — connected to a shared display wall (square avatar, viewport outline visible to others).
- Change your type in the Account settings (bottom-left user menu → Account).

---

## Interface Panels

The SAGE3 board interface is organized around a main menu and a set of collapsible panels. All panels can be moved and positioned anywhere on the board.

<p align="center">
<img width="700" src="images/features/features_control_widgets_1.jpeg">
</p>

### Applications Panel
Lists all available applications. Click to open at the center of your view, or drag to a specific position.

### Assets Panel
Provides access to all files uploaded to the current room.
- Displays filename, owner, type, date, and size.
- Search and sort files.
- Double-click to open a file with its default app. Drag to the board to place it at a specific location.
- Right-click for options: copy URL, download, delete.
- **Upload** button supports file and folder uploads (folder contents uploaded recursively).
- Multi-select with `Shift+click` or `Cmd/Ctrl+click`, then drag to board or press `Delete` to remove.

### Navigation Panel
- Minimap showing a simplified view of all apps on the board, with user cursors and viewports.
- Zoom in/out buttons and current zoom percentage.
- **Show All Apps** — adjusts view to fit all apps.
- **Lock View** — prevents accidental panning/zooming.
- **Clear Board** — removes all apps from the board.

### Users Panel
Shows all users currently on the board with their color-coded avatars. Click an avatar to:
- **Show Cursor** — jump your view to that user's cursor.
- **Show View** — jump to and match that user's view and zoom.
- **Follow** — continuously track that user's view.

### Annotation Panel
Freehand drawing layer overlaid on the board. Choose a color and draw directly on the board surface. Annotations are not applications — they live on a separate layer and can be cleared independently.
- **Clear My Lines** — removes only your annotations.
- **Clear All** — removes all annotations on the board.
- **Screenshot** — captures your current view.

### Plugins Panel
Lists uploaded plugin applications (custom web apps uploaded by users). Similar to the Applications panel but for user-contributed content. See [Application Development](Application-Development) for how to build and upload plugins.

---

## AI Features

SAGE3 integrates AI assistance directly into the board workflow. AI capabilities depend on which services are configured on the server.

**Chat application:**
- An AI-powered chat window that can be placed anywhere on the board.
- Supports multiple LLM backends: OpenAI (GPT-4 family), Llama (self-hosted), and Azure OpenAI.
- Chat context can reference content from the board.

**AI-powered analysis:**
- **PDF analysis** — Ask questions about an uploaded PDF document.
- **Image analysis** — AI-generated bounding box annotations on ImageViewer.
- **Web analysis** — Summarize or query content from a web page.

**SageCell — AI-assisted data science:**
- Python code cells backed by Jupyter kernels, placed directly on the board.
- Multiple users can work in different cells simultaneously, sharing the same kernel.
- Supports Python, R, and Julia.
- Rich output: text, images, Markdown, HTML, Plotly visualizations.

---

## Screen Sharing

Share your screen or a specific application window with everyone on the board. Powered by [Twilio](https://www.twilio.com) WebRTC video.

- Multiple users can share simultaneously — each stream appears as its own window.
- The stream owner can stop their share at any time.
- Sessions are automatically cleaned up after 6 hours of inactivity.
- Requires Twilio to be configured on the server (see [Server Deployment](Server-Deployment)).

---

## File and Asset Management

Files are uploaded per room and accessible across all boards in that room.

**Supported upload methods:**
- Drag and drop from your desktop directly onto the board.
- Use the Upload button in the Assets panel (supports folder upload).
- Save content from within apps (e.g., CodeEditor, Stickie, Notepad all have "Save to Asset Manager" buttons).

**Processing on upload:**
- Images are scaled to multiple resolutions and converted to WebP for efficient display.
- PDFs are rendered as images at multiple resolutions for fast page display.
- Large images are converted to DeepZoom tiled format automatically.

---

## Right-Click Context Menu

Right-clicking on the board background (not on an app) opens a quick-action menu with the most common board-level actions:

- Back to Room
- Zoom to fit all apps
- Clear the board
- Create a Stickie, SageCell, Screenshare, or Webview at the cursor position
- Toggle Light/Dark mode
- Toggle interface visibility (hides panels for display walls)
- Toggle app title display
- Toggle snap-to-grid
- Reset view
- Move main controller to cursor position

<p align="center">
<img width="350" src="images/features/features_control_widgets_5.jpeg">
</p>

---

## Notifications

Action feedback appears as toast notifications at the bottom center of the board. These disappear automatically after a few seconds.

<p align="center">
<img width="180" src="images/features/features_control_widgets_6.jpeg">
<img width="180" src="images/features/features_control_widgets_7.jpeg">
<img width="160" src="images/features/features_control_widgets_8.jpeg">
<img width="230" src="images/features/features_control_widgets_9.jpeg">
</p>

---

## Keyboard Shortcuts

See the [Shortcuts](Shortcuts) page for the full list. Common shortcuts:

| Action | Shortcut |
|---|---|
| Zoom to selected app | `Z` |
| Revert zoom | `Shift + Z` |
| Create Stickie | `Shift + S` |
| Draw mode (Pen) | `3` |
| Eraser mode | `4` |
| Lasso mode | `1` |
| Quick command bar | `Cmd + K` / `Ctrl + K` |
| Deselect / cancel | `ESC` |
| Help | `?` |
