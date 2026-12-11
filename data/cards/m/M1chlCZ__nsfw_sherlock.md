# M1chlCZ/nsfw_sherlock

⭐ 32 · Go · AGPL-3.0 · 推送 2026-12-09 · [GitHub](https://github.com/M1chlCZ/nsfw_sherlock) · 个人维护

**自托管的 NSFW 图片审核 API，本地运行无按量费用**

以 Go 编写、单二进制 + ONNX Runtime 运行模型的图片内容审核 API，部署在用户自己的服务器上，不含订阅或按图计费。支持 HTTP 与 gRPC 接口，分类照片与动漫图、检测显式区域，对 GIF 与视频按帧采样；提供 strict/balanced/lenient 决策策略与自定义阈值、带标注框的可解释输出、离线目录扫描报告，以及 Python/TypeScript/Go 三种 SDK。Docker 镜像内置模型与 OCR，二进制版不含 OCR，需自行下载模型与运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HTTP 与 gRPC 双接口，含 OpenAPI 3.1 描述与 Prometheus 指标
- strict/balanced/lenient 策略及按标签自定义阈值
- 返回越限规则、分数与带检测框的标注图
- 异步任务队列支持回调与签名校验

## 适用场景

- 在自有服务器上对用户上传图片做 NSFW 审核
- 对视频按帧采样并给出最严重帧定位
- 离线批量扫描图片目录并生成审核报告
- 审核申诉时展示带标注框的证据图

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L10: NSFW Sherlock is a free, open-source API that checks images for NSFW content on your own hardware.
> L15: - **Image checks:** Classify photos and anime, and detect explicit regions. Animated GIFs and videos are sampled ac
> L23: One Go binary runs the models with ONNX Runtime.

## 星数曲线

```mermaid
xychart-beta
    title "M1chlCZ/nsfw_sherlock 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-12-10", "2026-12-11"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-12 31 → 2026-12-11 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `67fe6c93d9e4` · [字段定义](../../DATASET.md)*
