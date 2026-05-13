**POD Mockup Compositor** 🎨

A single-file, fully offline web app for compositing product designs onto mockup images. No dependencies, no server, no data leaving your device.

**Features:**
- **Drag & drop** — upload PNG designs and mockup images (JPG/PNG) via file picker or drag-and-drop
- **Live compositing** — position, scale, rotate, and adjust opacity of designs on each mockup with real-time canvas preview
- **Magic-wand feather** — GPU-accelerated edge softening that follows the actual opaque shape of the design, not a bounding box
- **Blend modes** — Normal, Multiply, Overlay, Screen, and Soft Light
- **Per-card overrides** — fine-tune placement for individual mockups via a full-featured modal editor
- **Master controls** — apply global position/size/opacity/rotation/feather settings to all mockups at once
- **Presets** — save and recall master setting configurations
- **Export** — download individual composites or batch-export all as a ZIP
- **localStorage persistence** — designs, mockups, settings, and presets survive page refresh (images serialized as data URLs)
- **Dark mode** — toggle between light and dark themes
- **Zoom** — adjustable grid view and modal canvas zoom (25%–300%)

**Tech:** Vanilla HTML/CSS/JS — single file, zero dependencies, runs entirely in the browser.