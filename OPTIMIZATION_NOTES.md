# Wedding invitation optimization notes

This copy was optimized from the uploaded `WeddinProjectV2` archive.

## Changes made
- Converted all active JPEG/JPG photos and the page background to WebP.
- Resized large source photos to practical display dimensions (gallery originals max 2000 px).
- Created 700 px WebP thumbnails for the five engagement gallery tiles.
- Gallery tiles now lazy-load thumbnails; opening a photo in the lightbox loads the larger WebP.
- Story and couple photos use asynchronous image decoding and lazy loading.
- Background music is configured with `preload = "none"` and its URL is assigned only when a visitor chooses to play it.
- Combined duplicate Google Fonts stylesheet requests into one request.
- Updated all active asset paths and the Open Graph preview image to WebP.
- Removed unused original image files from `public/assets` in this deployable copy. The original uploaded ZIP remains the untouched backup.
- Excluded `.git` history from this optimized source ZIP.

## Asset reference audit
All runtime image, background, social-preview and audio paths found in the active application configuration were present in the uploaded archive. No active photo or audio reference was missing.

The source contained commented-out references to `eng3.JPG`, `eng4.JPG`, and `eng9.JPG`. These are not active runtime references; `eng4.JPG` and `eng9.JPG` were not present in the uploaded archive.

## Important
- Keep the original uploaded ZIP as a backup.
- Do not upload `.git`, `node_modules`, or a previous `dist` folder with this project.
- After extracting, run `npm ci` and `npm run build`.
- Test the deployed site on desktop and mobile, including the gallery lightbox and music button, before replacing the shared invitation link.
