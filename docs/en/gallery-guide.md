# Gallery Guide

## How to open

Open **Gallery** from the VSA sidebar.

![Gallery screen](../assets/screenshots/en/gallery-overview.webp)

[🏠 Document Top](../index.md) | [⚖️ Terms of Service](./terms.md) | [🔒 Privacy Policy](./privacy.md)

---


The gallery screen allows you to view imported photos in a list format, check detailed information, and perform operations such as adding favorites.

> **Note (Integral parameters)**
> Integral is supported, but some camera parameter values may not be recorded or displayed correctly.

## Display Modes

The gallery toolbar lets you switch the display format and the grouping.

### Grid View

Displays photos in a thumbnail grid format.

- Easy to visually check images
- Adjust how many columns appear in each row

### Table View

Displays photos in a list format.

- View file name, capture time, world name at a glance
- Click column headers to sort
- Resizable columns

Switch between grid and table with the toolbar icons.

### Grouping

In grid view, choose how photos are arranged with "Grouping" in the toolbar. Table view does not use grouping; sort with the column headers instead.

| Grouping | Description |
|----------|-------------|
| No grouping | Shows all photos in a single grid |
| By date | Groups photos by capture date. When sorted by world name, this becomes "By world" and groups photos by world |
| By folder | Browse photos by folder. Use the breadcrumb to move between levels, see child folders and photos stored directly in the folder, and search for folders by name or path |

When the window is narrow, toolbar buttons drop their text and show only icons, and actions that do not fit move into the "…" menu.

## Sorting

You can sort by the following items.

| Sort Item | Description |
|-----------|-------------|
| Created Date | File creation date |
| World Name | VRChat world name |
| File Name | Alphabetical order of file names |
| File Size | File size |
| Capture Time | Photo capture time (descending by default) |

How to sort:

1. Select an item from the sort dropdown in the toolbar
2. Toggle ascending/descending with the arrow button
3. In table view, you can also click column headers to sort

## Zoom Controls

You can change the thumbnail size in grid view.

### Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Zoom In | `Ctrl` + `=` |
| Zoom Out | `Ctrl` + `-` |

### Mouse Controls

- `Ctrl` + Mouse Wheel: Zoom centered on mouse position

### Slider

You can also adjust the size using the slider in the toolbar.

## Image Detail Sidebar

Click a photo to display a sidebar on the right showing detailed information.

### Displayed Information

**Basic Info:**
- Preview image (click to open in default app)
- File path
- File hash

**VRChat Info:**
- World name (copyable)
- Photographer name
- Capture time
- List of users in the instance

**Camera Info:**
- Camera type (VirtualLens2, Integral, FishEye, TelePortraitLens, or Normal Camera)
- VirtualLens2 parameters (Aperture, FocalLength, Exposure, etc.)
- Integral parameters (ShutterSpeed, BokehShape, etc.)
- Stored TelePortraitLens snapshot values when available
- FishEye parameters (recorded Lens and DoF values)

For Normal Camera photos, VSA records and displays only parameters it can confirm over OSC at capture time. Unconfirmed values are not included, and available fields depend on what OSC provides.

Photo details show the recorded focus mode for confirmed Normal Camera photos. When the mode is unspecified, the details show the camera’s startup default, **Off**.

Camera information is displayed in an accordion format and can be expanded by clicking.

### Image Detail Sidebar Buttons

The following buttons are arranged at the top of the detail sidebar:

#### QR Code Read Button

A "Read QR Code" button displays above the preview image in the detail sidebar.

**Features**:
- Auto-detect QR codes in images
- Support for multiple QR codes (detects all in image)
- Detected QR codes display with overlay on image

**How to Use**:
1. Click photo to open detail sidebar
2. Click "Read QR Code" button
3. QR codes auto-detect
4. Box displays on detected QR code

**Processing Detected Results**:
- **URL**: Click "Open in Browser" to open in browser
- **Text**: Click "Copy to Clipboard" to copy content
- Multiple code detection displays all codes

## Favorites

You can mark photos as favorites.

### How to Use

- Click the star icon on the thumbnail
- Click the star button in the detail sidebar
- Click the star icon in table view

Favorite status is saved locally and persists after restarting the app.

## Deleting Images

You can move unwanted images to the trash.

1. Click an image to open the detail sidebar
2. Click the trash icon
3. Select "Delete" in the confirmation dialog

Deleted images are moved to VSA's trash. Restore them from the trash or permanently delete them in selection mode.

## User Search

Search for photos containing specific users from the user list displayed in the detail sidebar.

### Click Username to Search

**Steps**:
1. Click photo to open detail sidebar
2. Click username from "List of users in the instance" section
3. Auto-navigate to user search screen
4. Photos containing that user display in list

### AND Search with Multiple Users

Search multiple users simultaneously to display only photos with all users.

See [Person Search Guide](person-search-guide.md) for details.

## Bulk Selection Feature

Select multiple photos at once to add them to favorites, add them to an album, rotate them, or move them to the trash.

### Start Selection Mode

1. Open the Gallery tab
2. Click "Selection Mode" in the toolbar
3. The selection tray appears in the lower right of the screen

The selection tray shows how many photos are selected and the actions available for them.

### Photo Selection and Deselection

**How to select**:
- Grid view: Click a thumbnail
- Table view: Click a row
- Click a selected photo again to deselect it

**Select all and clear selection**:
- "Select all" in the selection tray selects every photo in the current filter results
- While photos are selected, the same button becomes "Clear selection". It clears all selections and keeps selection mode on

### Selection Display

- Grid view: A check mark on the thumbnail
- Table view: The row is highlighted with a checkbox on the left
- The selection tray shows the number of selected photos

### Bulk Operations

With photos selected, use the selection tray for the following actions. When the window is narrow, buttons show only icons and actions that do not fit move into the "More actions" menu.

#### Add Favorites in Bulk

1. Select photos
2. Click "Add to favorites" in the selection tray

#### Move to Trash in Bulk

1. Select photos
2. Click "Move to trash" in the selection tray
3. Confirm in the dialog

#### Rotate in Bulk

1. Select photos
2. Click "Rotate 90° right" in the selection tray. To rotate 90° left or 180°, open "Change rotation direction" next to it

There is no confirmation dialog; the original files are overwritten right away. To undo, rotate in the opposite direction.

- PNG (the standard format for VRChat photos) keeps its image quality no matter how many times you rotate it. Photo metadata is kept too
- JPEG is compressed again, so quality drops slightly each time
- JXL-archived photos are not rotated. Restore them first

#### Add to an Album in Bulk

1. Select photos
2. Click "Album" in the selection tray, then choose "Add to album"
3. Choose the album

You can add up to 200 photos at a time.

### Exit Selection Mode

Click "Exit selection mode" in the selection tray, or click the same toolbar button again. All selections are cleared.

## Trash Tab

In the trash tab, confirm deleted photos, restore them, or permanently delete.

### Access Trash Tab

**Steps**:
1. Check tab menu above Gallery
2. Four tabs display: "Gallery", "Favorites", "Trash", and "Import"
3. Click "Trash"

### Trash View Features

Trash view uses a thumbnail grid. Each card shows the world name and days remaining before automatic deletion. More cards load as you scroll.

**Deleted Photo List**:
- Photos are listed by most recent deletion time
- Check the world name and days remaining before automatic deletion
- Select cards for bulk actions

### Restore Feature

Restore deleted photos to the gallery.

**Restore all**:
1. Open the Trash tab
2. Click "Restore all"
3. Confirm in the dialog

**Restore selected photos**:
1. Click "Selection Mode"
2. Select the photo cards to restore
3. Click "Restore (n)"
4. Confirm in the dialog

### Permanently Delete Feature

Deletes the photo files, thumbnails, and related information from the VSA trash. This cannot be undone.

**Delete all**:
1. Open the Trash tab
2. Click "Delete all"
3. Confirm in the dialog. All photos in the trash are permanently deleted

**Delete selected photos**:
1. Click "Selection Mode"
2. Select the photo cards to delete
3. Click "Delete (n)"
4. Confirm in the dialog

### Notes

**Retention**:
- Photos moved to the app trash are automatically deleted after 7 days

**About Permanent Deletion**:
- VSA removes the photo data from its trash, so it cannot be restored
- Back up important photos beforehand

## Keyboard Shortcuts

| Action | Shortcut |
|--------|----------|
| Zoom In | `Ctrl` + `=` |
| Zoom Out | `Ctrl` + `-` |
| Fullscreen | `F11` |

## Toolbar Operations

The toolbar is displayed at the top of the screen.

- Move mouse to the top of the screen (within 100px) to show
- Expand/collapse button to pin display
- Reload button to refresh the image list

## Performance

The gallery performs smoothly even with large numbers of images thanks to virtualization technology.

- Only renders images visible on screen
- Lazy loading of thumbnails

## Filters

Use the filter button in the toolbar to filter by capture date range, metadata presence, world name, username, or folder. Enter multiple usernames separated by commas for an AND search. Under **Folders**, search by folder name or path and select one or more folders; photos in the selected folders and their descendants are included. Use **Reset** in the filter menu to clear the conditions.
