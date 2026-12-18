# AI Auto Cropper MCP Technical Reference

## Endpoint & Transport

- **Base URL**: `https://aiautocropper.com/mcp`
- **Protocol**: Stateless Streamable HTTP (JSON-RPC 2.0)
- **Authentication**: None (zero auth, zero login, no paid plans or checkout)
- **Access Scope**: Read-only analysis tools; no server-side persistent storage or account state
- **Pricing & Licensing**: 100% free for personal and commercial use; repository documentation licensed under MIT

## Data Handling & Input Constraints

- **Supported Formats**: PNG and JPEG images only
- **Maximum Payload Size**: 10 MB per submitted scan
- **Privacy Model**:
  - Browser tools on `https://aiautocropper.com` process all photos locally in the browser without uploading.
  - The remote MCP endpoint processes only PNG/JPEG scans explicitly submitted by the user in tool calls.

## Client Configuration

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

## Tool Specifications

### 1. `detect_scanned_photos`

Detects individual photos arranged on a single flatbed album scan.

- **Input**: One explicitly submitted PNG or JPEG scan (`<= 10 MB`).
- **Output**:
  - Original scan width and height
  - Total detected photo count
  - Numbered crop boxes in both pixel coordinates and normalized coordinates
  - Interactive preview card
  - Direct browser workspace URL: `https://aiautocropper.com/split-multiple-photos-from-scan`

### 2. `trim_photo_borders`

Trims white or dark scanner borders around a single scanned print.

- **Input**:
  - One explicitly submitted PNG or JPEG scan (`<= 10 MB`)
  - Optional `aspect_ratio`: `auto`, `1:1`, `4:3`, `3:2`, `4:5`, `16:9`
- **Output**:
  - Original dimensions and trimmed dimensions
  - Border share removed
  - Interactive preview card
  - Direct browser workspace URL: `https://aiautocropper.com/auto-crop-photos`

### 3. `list_crop_presets`

Returns supported cropping modes, aspect ratio presets, and system limitations.

- **Input**: None
- **Output**:
  - Scan-split and border-trim mode descriptions
  - Print and social aspect ratio presets (`auto`, `1:1`, `4:3`, `3:2`, `4:5`, `16:9`)
  - Automatic cropping limits

## Known Limitations

- Sideways and upside-down scans are not rotated automatically.
- Complex overlaps between prints are not guaranteed to be detected completely.
- Four-point perspective correction and manual edge fine-tuning remain exclusive to the browser workspace.

## Support

- Contact: `support@aiautocropper.com`
