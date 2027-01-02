# fischerf/tokenkessel

⭐ 3 · C# · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/fischerf/tokenkessel) · 个人维护 · 中文 README

**面向 AMD RDNA3 显卡的 Windows 本地 LLM 推理服务器**

Windows 托盘应用，在本地启动 OpenAI 兼容 API 的 LLM 推理服务器，提供两种后端：默认为针对 Qwen4-35B-A3B（UD-IQ4_XS 量化）与 gfx1100 GPU 编译的 HIP 引擎，仅加载该特定 GGUF 模型；另一后端为 llama.cpp（Vulkan 构建）运行其他 GGUF 模型。托盘提供状态面板（速度、GPU 负载、显存）、自测与基准脚本、中英文界面。仅支持 Windows 10/11 x64 与 RX 7900 系列等 gfx1100 显卡，非 Qwen/Alibaba 或 AMD 官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置针对 Qwen4-35B-A3B 与 gfx1100 编译的 HIP 推理引擎，输出 OpenAI 兼容 API（127.0.0.1:8085/v1）
- 附带 llama.cpp（Vulkan 构建）后端以运行其他 GGUF 模型
- 托盘状态面板与自测/基准脚本，报告保存为文件
- README 载有桌面与 Thunderbolt eGPU 两种环境的实测数据

## 适用场景

- 在 Windows + RX 7900 XTX 上本地运行 Qwen4-35B-A3B
- 为支持 OpenAI 兼容 API 的客户端（含编码 agent 工具调用）提供本地推理端点
- 用 llama.cpp 后端运行其他 GGUF 模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Tray app with a status dashboard that runs a local, OpenAI-compatible LLM server with one of two backends:
> L5: - **Qwen4 Engine** (default): a bespoke HIP engine for **Qwen4-35B-A3B** (unsloth `UD-IQ4_XS`) on AMD RDNA3 (`gfx110
> L16: llama.cpp/Ollama** on the same card, OpenAI-compatible API at `http://127.0.0.1:8085/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "fischerf/tokenkessel 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `51875f488dcc` · [字段定义](../../DATASET.md)*
