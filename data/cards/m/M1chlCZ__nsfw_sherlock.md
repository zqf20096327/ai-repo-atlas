# M1chlCZ/nsfw_sherlock

⭐ 32 · Go · AGPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/M1chlCZ/nsfw_sherlock) · 个人维护

**自托管 NSFW 图片审核 API：在自己服务器上检测并脱敏**

用 Go 编写的图像内容审核 API，在自有硬件上运行 ONNX Runtime 推理，对照片与动漫图像做 NSFW 分类、显式区域检测，对 GIF 与视频按帧采样分析。提供 HTTP 与 gRPC 两种接口，输出判定原因、标注框图像与脱敏图像（模糊/像素化/涂黑）；支持 strict/balanced/lenient 策略及自定义阈值文件；可离线扫描目录生成 HTML/JSONL 报告；附 Python、TypeScript、Go SDK；可选 Tesseract OCR。单个 Go 二进制运行，提供 Docker/Helm 部署与 API key、限流、缓存等配置。视频扫描需宿主机安装 ffmpeg。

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

- HTTP/gRPC 双接口，含批量、异步任务与 SSE 状态事件
- 输出判定原因与标注/脱敏证据图，区域可打码共享
- strict/balanced/lenient 策略与自定义 per-label 阈值
- 离线扫描目录生成 HTML 审核报告与 JSONL

## 适用场景

- 为 UGC 平台在自己服务器上做图片/视频 NSFW 审核并留存证据
- 上传前对图像区域脱敏后用于申诉复核流程
- 离线批量扫描存量图片库并生成人工复核报告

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
    x-axis ["2026-12-03", "2026-12-10", "2027-01-02"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-12-03 31 → 2027-01-02 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `c0b20fcd3eff` · [字段定义](../../DATASET.md)*
