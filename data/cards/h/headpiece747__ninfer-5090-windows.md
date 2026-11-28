# headpiece747/ninfer-5090-windows

⭐ 96 · C++ · Apache-2.0 · 推送 2026-11-16 · [GitHub](https://github.com/headpiece747/ninfer-5090-windows) · 个人维护

**RTX 5090 专用的 Windows 原生本地 LLM 推理引擎**

NInfer 引擎的 Windows 原生移植版，用 MSVC 与 CUDA 13.3 在 Windows 11 x64 上编译，不依赖 WSL2 或 Docker。通过本地 CLI 或 OpenAI-/Anthropic 兼容 HTTP API 运行文本、图像、视频输入；单 GPU、单常驻模型，支持 262,144 上下文与 DFlash2/MTP 投机解码。随附 8 个针对 Qwen3.8-27B 四条 nvfp4 产物线的启动器，发布页提供压缩包下载，也可经 build_windows.bat 一键源码构建。限制：仅支持 RTX 5090（sm_120a），仅接受 v3 容器格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 8 个预置启动器覆盖 Qwen3.8-27B 的五条 nvfp4 产物线
- 支持 DFlash2 与 MTP 投机解码及全 262,144 上下文的视觉输入
- OpenAI-/Anthropic 兼容 HTTP API 与本地 CLI 两种运行方式
- 提供 build_windows.bat 一键自动构建（自动下载 FFmpeg/libjpeg-turbo）

## 适用场景

- 在 RTX 5090 上本地运行 Qwen3.8-27B 的多模态推理
- 通过 OpenAI 兼容 API 在本机搭建推理服务
- 复用前缀 checkpoint 加速长上下文重复请求

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: Docker. It runs text, image, and video prompts through a local CLI or OpenAI-/Anthropic-compatible
> L91: - Windows 11 x64 and an NVIDIA GeForce RTX 5090 (`sm_120a`);

## 星数曲线

```mermaid
xychart-beta
    title "headpiece747/ninfer-5090-windows 星数(近 16 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-29", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-11-28"]
    y-axis "stars" 71 --> 98
    line [74, 76, 77, 78, 82, 84, 73, 87, 88, 90, 91, 92, 94, 95, 96, 96]
```

2026-10-26 74 → 2026-11-28 96（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `5f72aee1464d` · [字段定义](../../DATASET.md)*
