# AI Auto Cropper MCP

[AI Auto Cropper](https://aiautocropper.com) 的远程 MCP 服务文档仓库。提供 100% 免费的相册扫描件自动拆分与扫描白边/黑边裁切能力。

## 在线工具直达

- [auto cropper](https://aiautocropper.com/) — 本地浏览器自动裁剪与主体框选工作台。
- [split multiple photos from a scan](https://aiautocropper.com/split-multiple-photos-from-scan) — 在浏览器本地将单张相册扫描件拆分为多张独立照片。
- [crop PDF images online](https://aiautocropper.com/crop-pdf-images) — 在线提取并裁剪 PDF 页面中的扫描照片。

## 产品定位与隐私说明

- **完全免费**：个人与商业用途均 100% 免费，无需登录账号，无付费套餐或结账流程。
- **浏览器本地处理**：网页工作台全程在本地浏览器处理照片，不上传用户图片。
- **远程 MCP 服务**：位于 `https://aiautocropper.com/mcp` 的无状态 Streamable HTTP JSON-RPC 2.0 端点无需鉴权，仅处理用户主动提交的 PNG 或 JPEG 扫描图（单张 <= 10 MB）。

## MCP 客户端配置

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

## 只读 MCP 工具列表

| 工具名称 | 功能说明 | 关键参数 | 返回内容 |
| :--- | :--- | :--- | :--- |
| `detect_scanned_photos` | 检测单张平板相册扫描件中的多张独立照片 | PNG/JPEG 扫描图（<= 10 MB） | 原图尺寸、照片数量、编号裁剪框（像素坐标与归一化坐标）、交互式预览卡片，以及工作台链接（`https://aiautocropper.com/split-multiple-photos-from-scan`） |
| `trim_photo_borders` | 裁切单张冲印照片扫描件周围的白色或深色扫描边框 | PNG/JPEG 扫描图（<= 10 MB），可选 `aspect_ratio`（`auto`、`1:1`、`4:3`、`3:2`、`4:5`、`16:9`） | 裁切前后尺寸、去除边框占比、交互式预览卡片，以及工作台链接（`https://aiautocropper.com/auto-crop-photos`） |
| `list_crop_presets` | 查询拆图与去边框模式、画幅预设及自动裁剪限制 | 无 | 相册拆图与去白边模式列表、冲印/社媒画幅比例预设及自动裁剪能力边界 |

## 能力边界与限制说明

- 横放或倒放的扫描照片不会自动旋转纠正。
- 照片之间存在复杂重叠时，不保证能够完整检出所有照片。
- 四点透视矫正与手动边缘微调保留在网页工作台内完成。

## 支持与许可

- 联系邮箱：`support@aiautocropper.com`
- 开源协议：MIT
