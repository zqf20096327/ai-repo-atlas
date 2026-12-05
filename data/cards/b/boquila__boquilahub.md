# boquila/boquilahub

⭐ 233 · Rust · AGPL-3.0 · 推送 2026-11-30 · [GitHub](https://github.com/boquila/boquilahub) · [官网](https://boquila.org/hub) · 个人维护

**跨平台运行自然保护监测 AI 模型的 GUI/TUI/CLI 应用**

BoquilaHUB 是一个跨平台应用，用于运行 AI 模型监测和保护自然，处理图像、视频、直播流或音频文件。提供 GUI、TUI 和 CLI 三种形态，可部署和调用 REST API（基于 axum），同一二进制适用于 IoT 设备、简单 GUI 工作流或多 GPU 服务器。模型从官网下载，也支持使用或移植自备模型。支持 CPU、NVIDIA CUDA、WebGPU 等运行时，Windows/Linux/macOS 提供发布二进制，也可从源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 GUI、TUI 和 CLI 三种使用形态
- 可部署和消费 REST API（基于 axum）
- 支持 CPU、NVIDIA CUDA、WebGPU 及远程 BoquilaHUB 运行时
- 支持使用或移植自备模型

## 适用场景

- 处理相机陷阱图像/视频识别野生动物
- 对实时画面流运行物种监测模型
- 在多 GPU 服务器上部署监测推理 API
- 处理生物声学音频文件

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: Cross-platform app to run AI models to monitor and protect nature.
> L16: - Deploy and consume REST APIs, with maximum efficiency. Powered by axum
> L17: - Scalable, same binary works for IoT systems, simple GUI workflows or multiple GPU servers.

## 星数曲线

```mermaid
xychart-beta
    title "boquila/boquilahub 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 232 --> 234
    line [233, 233]
```

2026-12-03 233 → 2026-12-05 233（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `8516f4b43b50` · [字段定义](../../DATASET.md)*
