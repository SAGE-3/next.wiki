# Quick Start Guide

Get up and running with SAGE3 in a few minutes.

[PDF Quick Start Guide](https://sage3.sagecommons.org/wp-content/uploads/2026/01/SAGE3-New-User-Guide-Jan-2026.pdf)

---

## 1. Get the Client

SAGE3 works in a **standard web browser** (Chrome recommended) and as a **desktop Electron client** (macOS, Windows, Ubuntu).

The Electron client unlocks additional features: CoBrowser (shared Firefox session), Webview streaming, and multi-display wall support.

- **Download the desktop client:** [sage3.sagecommons.org](https://sage3.sagecommons.org/?page_id=719)
- **Web browser:** navigate directly to a server URL (no install required)

---

## 2. Connect to a Server

Open the SAGE3 client (or go to a server URL in your browser). The Electron client comes pre-loaded with the public SAGE3 servers:

- **Chicago** — chicago.sage3.app
- **Hawaii** — manoa.sage3.app
- **Virginia Tech** — sage3.cs.vt.edu

You can also type in a custom server URL if your organization runs a private SAGE3 server. SAGE3 will validate the URL before connecting.

<!-- TODO: Screenshot of server selection screen -->

---

## 3. Log In

SAGE3 supports several login methods depending on what the server has enabled:

- **Google** — Sign in with your Google account
- **CILogon** — Federated login for university and research institution accounts
- **Apple** — Sign in with Apple
- **Guest** — No account required; enter a display name to join

<!-- TODO: Screenshot of login page -->

> Guest accounts are temporary. They are removed when the server restarts.

---

## 4. The Home Page: Rooms and Boards

After logging in you'll see the **Home page** — a list of rooms on the server.

### Rooms
A **Room** is a shared workspace. Rooms have their own file library (asset manager). A room can be public (visible to everyone) or private (PIN-protected).

- Click a room to view its boards.
- Click **+ Create Room** to create a new one.
- Private rooms show a lock icon — you'll need the PIN to enter.

### Boards
A **Board** is an infinite canvas inside a room where apps are placed and collaboration happens.

- Click a board to enter it.
- Click **+ Create Board** to create a new one.
- Boards can also be PIN-protected independently of the room.

<!-- TODO: Screenshot of home page showing rooms and boards -->

---

## 5. The Board

Once you enter a board, you'll see the **infinite canvas**. This is where everything happens.

### Navigating the Board

| Action | How |
|---|---|
| Pan | Left-click and drag on the background |
| Zoom in/out | Mouse wheel or two-finger trackpad scroll |
| Zoom to fit all apps | Navigation panel → "Show All Apps" |
| Zoom to a specific app | Select the app, press `Z` |
| Revert zoom | `Shift + Z` |
| Reset view | Right-click → Reset View |

When an app fills the screen, hold `Spacebar` and then use left-click drag to pan, or scroll to zoom.

---

## 6. The Interface

The board interface uses a set of collapsible panels anchored to a main menu.

<!-- TODO: Screenshot of board with panels labeled -->

### Main Menu
Located in the lower-left corner. Opens and closes the six panels.

### Applications Panel
Lists all available applications. Click to open an app at the center of your view, or **drag** the app name to place it at a specific location on the board.

### Assets Panel
Shows all files uploaded to the current room.
- **Drag** a file name onto the board to open it in its default viewer.
- **Double-click** a file name to open it at the center of your view.
- Click **Upload** to add files (supports folder upload).
- Or simply **drag files from your desktop** directly onto the board.

### Navigation Panel
Contains a **minimap** showing all apps on the board and user positions. Also includes zoom controls and the "Show All Apps" button.

### Users Panel
Shows all users on the board as color-coded avatars. Click an avatar to follow that user's view or jump to their cursor.

### Annotation Panel
Draw freehand on the board using the whiteboard tool. Annotations are on their own layer and don't interfere with apps.

### Plugins Panel
Lists custom plugin applications uploaded to the server.

---

## 7. Opening Applications

Applications are content windows on the board. There are two ways to open them:

**From the Applications Panel:**
- Click an app name → opens at the center of your view
- Drag an app name → places it where you drop it

**By dropping files on the board:**
- Drop an image → **ImageViewer**
- Drop a PDF → **PDFViewer**
- Drop a video → **VideoViewer**
- Drop a CSV → **CSVViewer**
- Drop a Markdown file → **Stickie**
- Drop an unsupported file → **AssetLink** (download button)

**By pasting content onto the board:**
- Paste a URL → **WebpageLink** (metadata preview card)
- Paste text → **Stickie** note

---

## 8. Working with Apps

**Select an app:** Click it. A teal outline appears and the toolbar shows below it.

**Move an app:** Click and drag an *unselected* app. (Deselect first by clicking the background or pressing `ESC`.)

**Resize an app:** Drag any edge or corner of the app window.

**App toolbar:** The toolbar appears below a selected app. Every app has **Zoom to App**, **Duplicate**, and **Close** by default, plus app-specific controls.

**Multi-select:** Hold `Shift` and drag on the board background to draw a lasso selection. Then move, duplicate, or close the selected group.

---

## 9. Uploading Files

Three ways to upload:

1. **Drag from desktop** → drop directly onto the board → file uploads and the appropriate app opens where you dropped it.
2. **Assets panel → Upload button** → select files or a folder.
3. **In-app save** → apps like CodeEditor, Stickie, and Notepad have a "Save to Asset Manager" button in their toolbar.

Uploaded files are available to all boards in the same room.

**What happens on upload:**
- Images → processed to multiple resolutions (WebP) for fast display. Very large images also get converted to DeepZoom format.
- PDFs → rendered page-by-page at multiple resolutions.
- All others → stored as-is.

---

## 10. Collaborating with Others

All board changes are synchronized in real time across every connected user.

**See other users:**
- Colored cursors show where everyone is working.
- Open the **Users panel** to see all users as avatars.

**Follow a user:**
- Click their avatar in the Users panel → select **Follow** to mirror their view continuously. Useful for presentations.

**Wall display users:**
- Users on a shared display wall should set their type to **Wall** (in Account settings). This shows a bounding box outline of the wall's viewport to all other users, helping them understand what is visible on the big screen.

**Annotations:**
- Open the Annotation panel, pick a color, and draw freehand on the board. Your annotations are visible to everyone.

---

## 11. Quick Reference: Common Tasks

| Task | How |
|---|---|
| Create a sticky note | Press `Shift + S` or drag "Stickie" from the Applications panel |
| Create a SageCell | Right-click board → SageCell |
| Share your screen | Open "Screenshare" from the Applications panel |
| Open a web page | Paste a URL onto the board |
| Write collaborative notes | Open "Notepad" from the Applications panel |
| Run Python code | Open "SageCell", select a kernel, write code, press `Shift + Enter` |
| Save a file | Drag from the Asset panel onto the board, or use in-app upload buttons |
| Zoom to all apps | `Navigation panel → Show All Apps` |
| Hide the interface | Right-click board → Show Interface (toggle off) |

---

## 12. Keyboard Shortcuts

See the full [Shortcuts](Shortcuts) page. Most-used shortcuts:

| Action | Shortcut |
|---|---|
| Zoom to selected app | `Z` |
| Revert zoom | `Shift + Z` |
| New Stickie | `Shift + S` |
| Draw mode (Pen) | `3` |
| Quick command bar | `Cmd + K` / `Ctrl + K` |
| Deselect / cancel | `ESC` |
| SageCell: run code | `Shift + Enter` |
| PDF: next page | `→` or `↓` |
| PDF: previous page | `←` or `↑` |
| Help | `?` |

---

## Next Steps

- [SAGE3 Features](SAGE3-Features) — full feature overview
- [Applications](Applications) — detailed documentation for every app
- [Shortcuts](Shortcuts) — complete keyboard shortcut reference
- [FAQ](FAQ) — common questions and answers
- [Server Deployment](Server-Deployment) — deploy your own SAGE3 server
