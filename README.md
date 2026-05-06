# Lora Labeler

A single-file browser app for renaming and captioning image datasets for LoRA training.

**Requirements:** Chrome or Edge (uses the File System Access API for read/write — no server needed).

## Usage

1. Open `lora-labeler.html` in Chrome/Edge.
2. Click **Open Folder** and grant read/write access to your image folder.
3. Optionally click **Rename All…** to rename images to `image1.jpg`, `image2.jpg`, etc.
4. Set a **Prefix** and **Suffix** (e.g. `1girl, masterpiece` / `absurdres`) — saved per folder.
5. Type a caption for each image and press **Save & Next** or `Ctrl+Enter`.
   - Each save writes a matching `.txt` file (`image1.txt`, etc.).
   - Green-bordered thumbnails = already captioned.
6. Scroll the mouse wheel over the image to zoom. Click **⟳** to reset to fit.
