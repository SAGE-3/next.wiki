# Applications

SAGE3 provides a variety of applications that can be placed on the infinite canvas of a board. Each application runs inside a resizable window and is synchronized across all connected users in real time.

For a high-level overview of SAGE3's features and how applications fit into the platform, see [SAGE3 Features](SAGE3-Features).

**Default Toolbar:** Every application includes a default toolbar with buttons to **Zoom to App**, **Duplicate**, and **Close**. The toolbars listed below describe the additional controls specific to each application.

---

## AssetLink

> *Opens automatically when files that are not natively supported by SAGE3 are dropped onto the board.*

Displays a download button to a file stored in the asset manager. Clicking the download icon will download the file locally to the user's computer.

![AssetLink](images/applications/applications_assetlink.jpeg)

![AssetLinkToolbar](images/applications/applications_assetlink_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download Asset | Download the linked file |

---

## BoardLink

Paste a SAGE3 board URL onto the canvas to create a BoardLink. It displays a minimap preview of the linked board, giving you a visual snapshot of its layout. Click to navigate directly to that board. Useful for organizing multi-board workflows or linking related workspaces.

<!-- TODO: Screenshot of BoardLink app -->
![BoardLink](images/applications/applications_boardlink.jpeg)

<!-- TODO: Screenshot of BoardLink toolbar -->
![BoardLinkToolbar](images/applications/applications_boardlink_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdDashboard.svg" width="20"> | Enter Board | Navigate to the linked board |
| | Update Board Name | Text input to edit the displayed board name (other-server links only) |

---

## Calculator

A simple calculator for performing basic arithmetic. Supports addition, subtraction, multiplication, and division with real-time results. A built-in history lets you review past calculations.

<!-- TODO: Screenshot of Calculator app -->
![Calculator](images/applications/applications_calculator.jpeg)

<!-- TODO: Screenshot of Calculator toolbar -->
![CalculatorToolbar](images/applications/applications_calculator_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdList.svg" width="20"> | View History | Opens a drawer showing past calculations |
| <img src="icons/applications/MdCopyAll.svg" width="20"> | Copy Result | Copies the current result to your clipboard |

---

## Chat

A messaging application for communicating with other users on the board. You can also interact with an AI assistant by typing `@S` at the beginning of your message. Chat windows can be placed anywhere on the canvas, letting you organize multiple conversations spatially alongside your other work.

<!-- TODO: Screenshot of Chat app -->
![Chat](images/applications/applications_chat.jpeg)

<!-- TODO: Screenshot of Chat toolbar -->
![ChatToolbar](images/applications/applications_chat_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download Transcript | Downloads the full chat history as a `.txt` file |

---

## Clock

Displays the current time for any timezone. Useful for distributed teams working across different time zones or for displaying clocks on shared display walls.

<!-- TODO: Screenshot of Clock app -->
![Clock](images/applications/applications_clock.jpeg)

<!-- TODO: Screenshot of Clock toolbar -->
![ClockToolbar](images/applications/applications_clock_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| | Timezone | Dropdown to select a timezone |
| | 24 Hour | Toggle switch between 12-hour and 24-hour format |
| | Color | Color picker to change the clock digit color |

---

## CodeEditor

A collaborative code editor for writing and reviewing code in real time. Changes are synchronized across all users, making it ideal for pair programming, code reviews, or group problem-solving. Supports many languages including Python, JavaScript, TypeScript, C/C++, Java, HTML, CSS, JSON, Markdown, R, and YAML.

<!-- TODO: Screenshot of CodeEditor app -->
![CodeEditor](images/applications/applications_codeeditor.jpeg)

<!-- TODO: Screenshot of CodeEditor toolbar -->
![CodeEditorToolbar](images/applications/applications_codeeditor_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| | Language | Dropdown to select the programming language |
| <img src="icons/applications/MdRemove.svg" width="20"> <img src="icons/applications/MdAdd.svg" width="20"> | Font Size -/+ | Decrease or increase the font size |
| <img src="icons/applications/MdLock.svg" width="20"> <img src="icons/applications/MdLockOpen.svg" width="20"> | Read Only / Edit | Toggle between locked and editable modes |
| <img src="icons/applications/MdFileUpload.svg" width="20"> | Save to Asset Manager | Upload the code to the server's asset manager |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download | Download the code as a file |
| <img src="icons/applications/MdSlideshow.svg" width="20"> | Preview | For Markdown or HTML, opens a rendered preview |

---

## CSVViewer

> *Opens automatically when a CSV file is uploaded to the board.*

A tabular viewer for CSV files. The table is rendered using virtualization for efficient handling of large datasets. View-only -- data manipulation is not supported.

<!-- TODO: Screenshot of CSVViewer app -->
![CSVViewer](images/applications/applications_csvviewer.jpeg)

<!-- TODO: Screenshot of CSVViewer toolbar -->
![CSVViewerToolbar](images/applications/applications_csvviewer_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download CSV | Download the original CSV file |

---

## DeepZoomImage

> *Opens automatically when a large image is uploaded and processed into DeepZoom format.*

A viewer for DeepZoom images -- a tiled format for displaying extremely large, high-resolution images efficiently. Large images uploaded to the asset manager are processed and converted to DeepZoom format automatically. Pan and zoom smoothly through the image at any scale.

<!-- TODO: Screenshot of DeepZoomImage app -->
![DeepZoomImage](images/applications/applications_deepzoomimage.jpeg)

**Toolbar:** Default toolbar only (Zoom to App, Duplicate, Close).

---

## Drawing

A collaborative drawing application built on the TLDraw library. Draw freehand, create shapes, and add text on a shared canvas. All actions are synchronized in real time across users, making it great for brainstorming, sketching diagrams, or visual communication.

<!-- TODO: Screenshot of Drawing app -->
![Drawing](images/applications/applications_drawing.jpeg)

<!-- TODO: Screenshot of Drawing toolbar -->
![DrawingToolbar](images/applications/applications_drawing_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdUndo.svg" width="20"> | Undo | Undo the last action |
| <img src="icons/applications/MdRedo.svg" width="20"> | Redo | Redo the last undone action |
| <img src="icons/applications/MdZoomInMap.svg" width="20"> | Zoom to Fit | Fit the entire canvas into the window |
| <img src="icons/applications/MdZoomOutMap.svg" width="20"> | Zoom to 100% | Reset zoom level |
| <img src="icons/applications/RiUserFollowFill.svg" width="20"> | Follow Me | Other users' views follow your camera position |
| <img src="icons/applications/MdSaveAlt.svg" width="20"> | Export Image | Export the drawing as an image on the board |

---

## ImageViewer

> *Opens automatically when an image is uploaded to the board.*

Displays uploaded images in common formats (JPEG, PNG, etc.). After uploading, images are scaled to multiple resolutions and converted to WebP for fast display. The viewer dynamically selects the best resolution based on window size, display DPI, and board zoom level. The original file is preserved for download. Supports AI-generated annotation overlays when available.

<!-- TODO: Screenshot of ImageViewer app -->
![ImageViewer](images/applications/applications_imageviewer.jpeg)

<!-- TODO: Screenshot of ImageViewer toolbar -->
![ImageViewerToolbar](images/applications/applications_imageviewer_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download Image | Download the original image file |
| <img src="icons/applications/HiPencilAlt.svg" width="20"> | Annotations | Toggle AI-generated annotation boxes (when available) |

---

## Map

An interactive map powered by MapGL. Navigate by panning and zooming with the mouse or keyboard. Navigation is synchronized across all users so everyone sees the same view. Switch between street and satellite views, search for locations by address, and overlay GeoJSON or GeoTIFF data layers from uploaded assets.

<!-- TODO: Screenshot of Map app -->
![Map](images/applications/applications_map.jpeg)

<!-- TODO: Screenshot of Map toolbar -->
![MapToolbar](images/applications/applications_map_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| | Address Search | Text input to search for a place or address |
| <img src="icons/applications/MdMap.svg" width="20"> | Street Map | Switch to the OpenStreetMap base layer |
| <img src="icons/applications/MdTerrain.svg" width="20"> | Satellite Map | Switch to the satellite imagery base layer |
| <img src="icons/applications/MdAdd.svg" width="20"> | Add Layer | Overlay GeoJSON or GeoTIFF data from the asset manager |

---

## Notepad

A collaborative rich-text editor for writing formatted documents together in real time. Supports text styling (bold, italic, underline, strikethrough), font sizes, colors, alignment, and lists. Edits from all users are merged seamlessly. The finished document can be downloaded as an HTML file.

<!-- TODO: Screenshot of Notepad app -->
![Notepad](images/applications/applications_notepad.jpeg)

<!-- TODO: Screenshot of Notepad toolbar -->
![NotepadToolbar](images/applications/applications_notepad_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| **B** *I* <u>U</u> ~~S~~ | Bold / Italic / Underline / Strike | Text formatting toggles |
| | Font Size | Dropdown menu: Small, Medium, or Large |
| | Font Color | Dropdown menu to change the text color |
| | Background Color | Dropdown menu to change the text highlight color |
| <img src="icons/applications/MdFormatAlignLeft.svg" width="20"> <img src="icons/applications/MdFormatAlignCenter.svg" width="20"> <img src="icons/applications/MdFormatAlignRight.svg" width="20"> <img src="icons/applications/MdFormatAlignJustify.svg" width="20"> | Alignment | Left, center, right, or justify |
| <img src="icons/applications/MdOutlineList.svg" width="20"> <img src="icons/applications/MdOutlineFormatListNumbered.svg" width="20"> | Bullet / Numbered List | Toggle list formatting |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download as HTML | Export the document as an `.html` file |
| <img src="icons/applications/MdRefresh.svg" width="20"> | Reconnect | Re-establish the collaboration connection |

---

## PDFViewer

> *Opens automatically when a PDF is uploaded to the board.*

View PDF documents uploaded to the asset manager. PDFs are processed server-side into images at multiple resolutions for fast display. Navigate through pages, display multiple pages simultaneously to maximize screen space, and download the original PDF.

<!-- TODO: Screenshot of PDFViewer app -->
![PDFViewer](images/applications/applications_pdfviewer.jpeg)

<!-- TODO: Screenshot of PDFViewer toolbar -->
![PDFViewerToolbar](images/applications/applications_pdfviewer_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdRemove.svg" width="20"> <img src="icons/applications/MdAdd.svg" width="20"> | Remove / Add Page | Change how many pages are visible at once |
| <img src="icons/applications/MdSkipPrevious.svg" width="20"> | First Page | Jump to the first page |
| <img src="icons/applications/MdNavigateBefore.svg" width="20"> | Previous Page | Go to the previous page |
| <img src="icons/applications/MdNavigateNext.svg" width="20"> | Next Page | Go to the next page |
| <img src="icons/applications/MdSkipNext.svg" width="20"> | Last Page | Jump to the last page |
| <img src="icons/applications/MdFastRewind.svg" width="20"> | Back 10 | Jump 10 pages backward |
| <img src="icons/applications/MdFastForward.svg" width="20"> | Forward 10 | Jump 10 pages forward |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download PDF | Download the original PDF file |

---

## Poll

Create polls and vote on options in real time. Set a question, add multiple answer choices, and let participants vote. Results are displayed as a horizontal bar graph that updates live as votes come in.

<!-- TODO: Screenshot of Poll app -->
![Poll](images/applications/applications_poll.jpeg)

**Toolbar:** Default toolbar only (Zoom to App, Duplicate, Close).

---

## SageCell

A computational code cell backed by a Jupyter kernel. Write and execute Python, R, or Julia code with results displayed directly in the cell. Supports rich output formats including text, Markdown, images, PDF, HTML, and Plotly visualizations. Cells can be resized, moved, and duplicated for rapid prototyping. Code is synchronized across users. Uses the Monaco editor for a modern coding experience.

<!-- TODO: Screenshot of SageCell app -->
![SageCell](images/applications/applications_sagecell.jpeg)

<!-- TODO: Screenshot of SageCell toolbar -->
![SageCellToolbar](images/applications/applications_sagecell_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdAdd.svg" width="20"> | Create Kernel | Create a new Jupyter kernel |
| <img src="icons/applications/MdArrowDropDown.svg" width="20"> | Select Kernel | Choose an existing kernel (Python, R, Julia) |
| <img src="icons/applications/MdPlayArrow.svg" width="20"> | Run | Execute the current cell |
| <img src="icons/applications/VscRunAll.svg" width="20"> | Run All | Execute all SageCell apps on the board |
| <img src="icons/applications/VscRunAbove.svg" width="20"> | Run To Here | Execute all cells ranked above this one |
| <img src="icons/applications/VscRunBelow.svg" width="20"> | Run From Here | Execute all cells ranked below this one |
| <img src="icons/applications/MdStop.svg" width="20"> | Stop | Interrupt the running execution |
| <img src="icons/applications/MdHelp.svg" width="20"> | Help | Open the SageCell help reference |
| <img src="icons/applications/MdRemove.svg" width="20"> <img src="icons/applications/MdAdd.svg" width="20"> | Font Size -/+ | Decrease or increase the font size |
| <img src="icons/applications/MdFileUpload.svg" width="20"> | Save to Asset Manager | Upload the code to the asset manager |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download | Download the code as a `.py`, `.R`, or `.jl` file |

---

## Screenshare

Share your screen or a specific application window with everyone on the board. Multiple users can share simultaneously, and each stream appears as its own resizable window on the canvas. Video quality adjusts automatically to available bandwidth. Sessions are limited to 75 minutes by default, but a new session can be started immediately.

<!-- TODO: Screenshot of Screenshare app -->
![Screenshare](images/applications/applications_screenshare.jpeg)

<!-- TODO: Screenshot of Screenshare toolbar -->
![ScreenshareToolbar](images/applications/applications_screenshare_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdScreenShare.svg" width="20"> | Stop Stream | End the screen sharing session (visible to the stream owner only) |

---

## Stickie

Virtual sticky notes for quick text entry. Choose from multiple colors, resize the note, and adjust the font size. Notes can be locked to prevent editing by other users. Content can be saved or downloaded as Markdown. Uploading a `.md` file from the asset manager will open it as a new Stickie.

<!-- TODO: Screenshot of Stickie app -->
![Stickie](images/applications/applications_stickie.jpeg)

<!-- TODO: Screenshot of Stickie toolbar -->
![StickieToolbar](images/applications/applications_stickie_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdRemove.svg" width="20"> <img src="icons/applications/MdAdd.svg" width="20"> | Font Size -/+ | Decrease or increase the font size |
| <img src="icons/applications/MdLock.svg" width="20"> <img src="icons/applications/MdLockOpen.svg" width="20"> | Lock / Unlock | Prevent or allow editing by other users (owner only) |
| <img src="icons/applications/MdStickyNote2.svg" width="20"> | Color | Change the stickie color |
| <img src="icons/applications/MdFileUpload.svg" width="20"> | Save to Asset Manager | Upload the note as a `.md` file |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download as Markdown | Download the note as a `.md` file |

---

## Timer

A countdown timer synchronized across all users. Set a duration, then start, pause, or reset the timer. Changes are reflected immediately for all participants. Useful for timeboxing activities, presentations, or group exercises. Multiple timers can run simultaneously.

<!-- TODO: Screenshot of Timer app -->
![Timer](images/applications/applications_timer.jpeg)

**Toolbar:** Default toolbar only (Zoom to App, Duplicate, Close).

---

## VideoViewer

> *Opens automatically when a video is uploaded to the board.*

Play web-compatible video files (MP4 preferred). Playback position is synchronized across users on a best-effort basis. Videos are muted by default to prevent audio feedback. You can capture a frame as a screenshot, which creates a new ImageViewer on the board.

<!-- TODO: Screenshot of VideoViewer app -->
![VideoViewer](images/applications/applications_videoviewer.jpeg)

<!-- TODO: Screenshot of VideoViewer toolbar -->
![VideoViewerToolbar](images/applications/applications_videoviewer_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdPlayArrow.svg" width="20"> <img src="icons/applications/MdPause.svg" width="20"> | Play / Pause | Control playback |
| <img src="icons/applications/MdLoop.svg" width="20"> | Loop | Toggle looping |
| <img src="icons/applications/MdVolumeOff.svg" width="20"> <img src="icons/applications/MdVolumeUp.svg" width="20"> | Mute / Unmute | Toggle audio |
| <img src="icons/applications/MdGraphicEq.svg" width="20"> | Seek Slider | Scrub through the video with time display |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download Video | Download the original video file |
| <img src="icons/applications/MdScreenshotMonitor.svg" width="20"> | Screenshot | Capture the current frame as an image on the board |
| <img src="icons/applications/MdInfoOutline.svg" width="20"> | Info | View file metadata |

---

## WebpageLink

Paste a URL onto the board to create a WebpageLink. It fetches and displays metadata from the URL (title, description, and preview image), giving you context about the linked content. From there, you can open the page in a Webview on the board, in your system browser, or copy the URL.

<!-- TODO: Screenshot of WebpageLink app -->
![WebpageLink](images/applications/applications_webpagelink.jpeg)

<!-- TODO: Screenshot of WebpageLink toolbar -->
![WebpageLinkToolbar](images/applications/applications_webpagelink_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdWeb.svg" width="20"> | Open in SAGE3 | Open the URL in a new Webview app on the board |
| <img src="icons/applications/MdViewSidebar.svg" width="20"> | Stream Webview | Stream the webview content (Electron client) |
| <img src="icons/applications/MdDesktopMac.svg" width="20"> | Open in Desktop | Open the URL in your system browser |
| <img src="icons/applications/MdCopyAll.svg" width="20"> | Copy URL | Copy the URL to your clipboard |
| <img src="icons/applications/MdFileUpload.svg" width="20"> | Save to Asset Manager | Save the link as a `.url` file |
| <img src="icons/applications/MdFileDownload.svg" width="20"> | Download Link | Download as a `.url` file |

---

## Webview

An embedded web browser within the board. Enter any URL to load a web page directly on the canvas. Navigation (back, forward, URL changes) is synchronized across users, though scroll position is local to each user. Webviews are muted by default. Hold `Ctrl` (or `Cmd` on Mac) and click a link to open it in a new Webview. Best used with public content such as dashboards, documentation, or Google Docs.

<!-- TODO: Screenshot of Webview app -->
![Webview](images/applications/applications_webview.jpeg)

**Toolbar (Electron client):**

<!-- TODO: Screenshot of Webview toolbar -->
![WebviewToolbar](images/applications/applications_webview_toolbar.jpeg)

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdArrowBack.svg" width="20"> | Back | Navigate back |
| <img src="icons/applications/MdArrowForward.svg" width="20"> | Forward | Navigate forward |
| <img src="icons/applications/MdRefresh.svg" width="20"> | Reload | Refresh the current page |
| | URL Bar | Text input to view or change the current URL |
| <img src="icons/applications/MdCallReceived.svg" width="20"> | Revert to Shared URL | Reset to the URL shared with all users |
| <img src="icons/applications/MdCallMade.svg" width="20"> | Update Shared URL | Push your current URL to all users |
| <img src="icons/applications/MdAdd.svg" width="20"> <img src="icons/applications/MdRemove.svg" width="20"> | Zoom In / Out | Adjust the page zoom level |
| <img src="icons/applications/MdVolumeOff.svg" width="20"> | Mute | Toggle audio |
| <img src="icons/applications/MdFileUpload.svg" width="20"> | Save URL | Save the URL to the asset manager |
| <img src="icons/applications/MdCopyAll.svg" width="20"> | Copy URL | Copy the URL to your clipboard |
| <img src="icons/applications/MdOpenInNew.svg" width="20"> | Open in Desktop | Open the URL in your system browser |

**Toolbar (Web browser client):**

| Icon | Name | Description |
|------|------|-------------|
| <img src="icons/applications/MdOpenInNew.svg" width="20"> | Open | Open the URL in a new browser tab |
| <img src="icons/applications/MdCopyAll.svg" width="20"> | Copy URL | Copy the URL to your clipboard |
