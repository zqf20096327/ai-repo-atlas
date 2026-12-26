# siriwiz/wizza-engine

⭐ 22 · C++ · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/siriwiz/wizza-engine) · [官网](https://wizzaengine.netlify.app/) · 个人维护

**本地 LLM 推理引擎：给本地用户运行 GGUF 模型并提供 OpenAI/Anthropic 兼容 API**

面向 Windows 与 Linux 的本地大模型推理引擎，读取 GGUF 格式模型文件，内置启动器（WIZZA.cmd）、桌面客户端与性能监控面板，运行时通过 localhost:8090 提供服务，API 同时兼容 OpenAI 与 Anthropic 格式。内置 AutoTune 按硬件自动选择设置，桌面端显示预填充速度、解码速度与剩余显存。Windows 版要求 NVIDIA GPU 与 CUDA 12；Linux 需自行编译，依赖 Python 3.10+、CMake、Ninja 与 CUDA Toolkit。附带视觉投影器下载机制以支持图像输入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 OpenAI 与 Anthropic 两种格式的 API
- 内置 AutoTune，按硬件自动选择运行设置
- 桌面端实时显示预填充速度、解码速度与剩余 VRAM
- 支持 CPU+GPU 混合路由与 64K/256K 等上下文窗口选择

## 适用场景

- 在本地 NVIDIA GPU 上离线运行 GGUF 模型聊天
- 用 OpenAI/Anthropic 兼容 API 接入本地推理服务
- 为局域网内的 OpenCode 等工具提供本地模型端点

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10:  API OpenAI + Anthropic
> L54: Run `WIZZA.cmd`. In the launcher, choose **Select model**, pick your model and choose a mode if prompted. Select **


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8ddc97410442` · [字段定义](../../DATASET.md)*
