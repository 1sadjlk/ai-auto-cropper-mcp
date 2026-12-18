---
description: Detect separate photos in a flatbed album scan and preview numbered crop boxes
---

Call `detect_scanned_photos` on the user's PNG or JPEG flatbed scan (<= 10 MB), list the original dimensions and each numbered crop box (`id`, `x`, `y`, `width`, `height`, `angle`, `aspect_ratio`), and include the returned AI Auto Cropper workspace link (`https://aiautocropper.com/split-multiple-photos-from-scan`) for local edge fine-tuning and ZIP export.
