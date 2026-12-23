# M1chlCZ/nsfw_sherlock

⭐ 32 · Go · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/M1chlCZ/nsfw_sherlock) · 个人维护

**自托管的 NSFW 图片审核 API：在自己服务器上本地检测**

用 Go 编写的免费开源图片内容审核 API，在自己的硬件上运行 ONNX Runtime 模型检测 NSFW 内容，无订阅或按图计费。提供 HTTP 与 gRPC 接口，支持照片/动漫分类、显式区域检测、GIF 与视频逐帧采样；内置 strict/balanced/lenient 策略及自定义阈值；输出可解释的判定原因与标注图，可对检测区域做模糊/像素化/黑条脱敏；附带离线目录扫描生成 HTML 报告、Python/TypeScript/Go SDK、可选 Tesseract OCR。Docker 与 Helm 部署，二进制不含 OCR；代码 AGPL-3.0，模型许可另行适用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP/gRPC 双接口，含 base64/URL/批量/视频/异步任务端点
- strict/balanced/lenient 策略与自定义 per-label 阈值 JSON
- 标注证据图与脱敏输出（blur/pixelate/black）
- Helm chart 支持 API key、自动伸缩与 CUDA GPU 节点

## 适用场景

- 在自己的服务器上检测用户上传图片是否含 NSFW 内容
- 对上传媒体生成带检测框的审核证据或脱敏图片
- 离线批量扫描一个目录并生成 HTML 审核报告

## 场景标签

`目标检测` `图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L10: NSFW Sherlock is a free, open-source API that checks images for NSFW content on your own hardware.
> L15: - **Image checks:** Classify photos and anime, and detect explicit regions. Animated GIFs and videos are sampled ac
> L24: One Go binary runs the models with ONNX Runtime.

## 星数曲线

```mermaid
xychart-beta
    title "M1chlCZ/nsfw_sherlock 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-10", "2026-12-23"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-24 31 → 2026-12-23 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a01869811c99` · [字段定义](../../DATASET.md)*
