# headpiece747/ninfer-5090-windows

⭐ 96 · C++ · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/headpiece747/ninfer-5090-windows) · 个人维护

**面向 RTX 5090 的本地 LLM 推理引擎 Windows 原生移植**

NInfer 引擎（C++/CUDA）的 Windows 原生移植版，在 Windows 11 x64 上用 MSVC 与 CUDA 13.3 编译，无需 WSL2 或 Docker。通过本地 CLI 或 OpenAI/Anthropic 兼容 HTTP API 运行文本、图像、视频提示，单 GPU 单常驻模型，支持 Qwen3.8-27B 的五类 nvfp4 量化产物与 DFlash2/MTP 投机解码，全部 8 个启动器支持视觉与 262,144 token 上下文。模型不预构建下载，由脚本按固定版本拉取源权重并用自带转换器本地生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI/Anthropic 兼容 HTTP API 与本地 CLI 两种运行方式
- 五类 nvfp4 量化 Qwen3.8-27B 产物，8 个预配置启动器
- DFlash2/MTP 投机解码，262,144 token 上下文与视觉输入
- v3 产物支持前缀 KV 复用与资源感知调度

## 适用场景

- 在 RTX 5090 单卡上本地部署 Qwen3.8-27B 推理服务
- 需要长上下文（262,144）与图像/视频输入的本地推理
- 通过 OpenAI 兼容 API 为本地应用接入模型输出

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L7: Docker. It runs text, image, and video prompts through a local CLI or OpenAI-/Anthropic-compatible
> L8: HTTP APIs. The runtime is deliberately specialized: one GPU, one resident model, and a configurable
> L87: Upstream builds on 64-bit Linux only. This tree carries a Windows layer that compiles the

## 星数曲线

```mermaid
xychart-beta
    title "headpiece747/ninfer-5090-windows 星数(近 7 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-27", "2026-12-03", "2026-12-05", "2026-12-17"]
    y-axis "stars" 91 --> 97
    line [92, 94, 95, 96, 95, 96, 96]
```

2026-11-18 92 → 2026-12-17 96（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `73f1786c1df4` · [字段定义](../../DATASET.md)*
