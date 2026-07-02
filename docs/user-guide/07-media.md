# Media

Upload, organize, and use images, videos, fonts, and documents. The Media workspace lives at `/admin/media`.

---

## Overview

The Media workspace works like an OS file manager — with folders, bulk operations, usage tracking, and pluggable storage adapters for when you outgrow local disk.

```
┌────────────────┬──────────────────────────────────────────┐
│  Sidebar       │  Media grid / list                       │
│                │                                          │
│  📁 Images     │  [thumbnail] [thumbnail] [thumbnail]     │
│  📁 Videos     │  file.jpg    logo.svg    hero.webp        │
│  📁 Documents  │                                          │
│  📁 Fonts      │  [thumbnail] [thumbnail] [thumbnail]     │
│  ★ Favorites   │  ...                                     │
│                │                                          │
│  [Upload]      │  ← Upload button or drag files here      │
└────────────────┴──────────────────────────────────────────┘
```

---

## Uploading files

### Drag and drop

Drag files from your computer directly onto the media workspace. Multiple files upload in parallel.

### Upload button

Click **Upload** in the sidebar. A file picker opens — select one or multiple files.

### Uploading from the visual editor

When you select an **Image** node on the canvas, the properties panel has an **Upload** button. This opens the media picker modal where you can upload a new file or select an existing one.

---

## Folders

Folders help you organize large media libraries.

- **Create a folder** — right-click in the sidebar or click **New folder**.
- **Move files** — drag files onto a folder, or select files and use **Move to folder**.
- **Smart folders** — automatically collect files that match a filter (e.g., all `.webp` files, all files unused in any page).

---

## Searching and filtering

The search bar at the top of the media workspace filters by filename. You can also filter by:

- **File type** — images, videos, audio, documents, fonts.
- **Usage** — files used on published pages, files used in drafts, unused files.
- **Date uploaded** — newest first, oldest first.

---

## Using media in pages

### In the visual editor

1. Select an **Image** node (or drop a new Image module onto the canvas).
2. In the properties panel, click the image picker button.
3. Browse or search the media library.
4. Click a file to select it. The image appears on the canvas immediately.

### In the content editor

In the body editor, use the slash menu → **Media** to insert an image or video. You can also paste an image URL directly.

---

## File details

Click any file in the media grid to open its detail panel:

| Field | Description |
|---|---|
| **Filename** | Original filename. Click to rename. |
| **Dimensions** | Width × height for images |
| **File size** | Compressed size on disk |
| **Uploaded** | Date and time |
| **Used in** | Pages and content entries that reference this file |
| **Alt text** | Default alt text (overridable per-use) |
| **Replace** | Upload a new file at the same URL |

---

## Replacing a file

If you need to update an image (new version, better quality), use **Replace** in the file detail panel. The file is replaced at the same URL — all pages that reference it automatically show the new version after publish.

---

## Bulk operations

Select multiple files using the checkbox in the top-left of each thumbnail (or **Select all**):

| Operation | Description |
|---|---|
| **Move** | Move selected files to a folder |
| **Delete** | Delete selected files (warns if files are in use) |
| **Download** | Download files as a zip |
| **Tag** | Apply a tag to all selected files |

---

## Usage tracking

Instatic tracks every page and content entry that references a media file. In the file detail panel, the **Used in** list shows:

- Which pages embed the image.
- Which content entries have it as featured media.
- Which Visual Components reference it.

This prevents accidental deletion of files that are actively in use.

---

## Responsive images

When you use an image in the visual editor, Instatic automatically:

1. Generates a `srcset` with multiple widths.
2. Calculates appropriate `sizes` values based on the layout (column width, breakpoints).
3. Outputs a `<picture>` element with correct format negotiation at publish time.

You don't need to manage this manually.

---

## Storage adapters

By default, media is stored on local disk in `UPLOADS_DIR`. For larger deployments you can switch to a cloud storage adapter via a plugin:

- **S3-compatible** (AWS S3, Cloudflare R2, Backblaze B2, MinIO)
- **Google Cloud Storage**

Install the storage plugin, configure credentials, and all new uploads go to cloud storage. Existing files are migrated at your discretion.

---

## Fonts

Custom fonts can be uploaded in the Media workspace. Upload a `.woff2`, `.woff`, or `.ttf` file and it becomes available in the Design System font picker.

After uploading:
1. Go to **Settings → Design → Typography**.
2. Set your custom font as the body or heading font.
3. Instatic generates the `@font-face` declaration automatically.

---

## What's next?

- **Use images in pages** → [Visual Editor](03-visual-editor.md)
- **Set a featured image for a post** → [Content Writing](04-content-writing.md)
- **Deploy with cloud storage** → [Deployment](15-deployment.md)
