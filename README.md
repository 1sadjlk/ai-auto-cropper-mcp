# AI Auto Cropper MCP

Remote MCP server and documentation for [AI Auto Cropper](https://aiautocropper.com) — a 100% free toolset for splitting flatbed album scans into individual photos and trimming scanner borders.

## Live Browser Tools

- [auto cropper](https://aiautocropper.com/) — Local browser workspace for automatic photo cropping and subject framing.
- [split multiple photos from a scan](https://aiautocropper.com/split-multiple-photos-from-scan) — Split multi-photo flatbed scans into separate image files locally.
- [crop PDF images online](https://aiautocropper.com/crop-pdf-images) — Extract and crop scanned images from PDF pages in the browser.

## Overview & Privacy

- **100% Free**: Free for both personal and commercial use. No login required, no paid plans, and no checkout.
- **Browser Workspace Privacy**: Web tools process your photos locally in your browser without uploading files.
- **Remote MCP Server**: The stateless Streamable HTTP JSON-RPC 2.0 endpoint at `https://aiautocropper.com/mcp` requires zero authentication and processes only PNG or JPEG scans (up to 10 MB) that you explicitly submit.

## MCP Configuration

```json
{
  "mcpServers": {
    "aiautocropper": {
      "type": "http",
      "url": "https://aiautocropper.com/mcp"
    }
  }
}
```

## Read-Only MCP Tools

| Tool | Purpose | Key Inputs | Returned Output |
| :--- | :--- | :--- | :--- |
| `detect_scanned_photos` | Detect separate photos on one flatbed album scan | PNG/JPEG scan (<= 10 MB) | Original image dimensions, photo count, numbered crop boxes (pixel and normalized), interactive preview card, and workspace URL (`https://aiautocropper.com/split-multiple-photos-from-scan`) |
| `trim_photo_borders` | Trim white or dark scanner borders around one scanned print | PNG/JPEG scan (<= 10 MB), optional `aspect_ratio` (`auto`, `1:1`, `4:3`, `3:2`, `4:5`, `16:9`) | Before/after dimensions, border share removed, interactive preview card, and workspace URL (`https://aiautocropper.com/auto-crop-photos`) |
| `list_crop_presets` | Inspect available cropping modes, aspect presets, and limits | None | Scan-split and border-trim modes, print/social aspect presets, and automatic cropping limits |

## Honest Limits

- Sideways and upside-down scans are not rotated automatically.
- Complex overlaps are not guaranteed to be detected completely.
- Four-point perspective correction and manual edge fine-tuning stay in the web workspace.

## Support & License

- Support: `support@aiautocropper.com`
- License: MIT
