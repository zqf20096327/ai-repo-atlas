# yasakani-dev/yasakani

⭐ 213 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/yasakani-dev/yasakani) · 个人维护

**在单张 RTX GPU 上本地运行 Qwen 等大模型的推理引擎**

YASAKANI 是一个本地 LLM 推理引擎，通过 4-bit/混合量化将 Qwen3.8-27B、Qwen4-35B-A3B（实验性支持 Inkling-2 Mini、Gemma 4 31B）运行在 12–32 GB 显存的单卡 PC 上。提供浏览器 GUI（聊天、会话分支、文件附件、诊断、代码编辑），并暴露 OpenAI 兼容 API 供 Cursor、Cline、Claude Code 等工具接入。Windows 提供免编译快速启动包，Linux/V100/HIP 需从源码构建；开发者仅在 RTX 5090 上实测，其他 GPU 速度与兼容性不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个量化配置（4 模型家族），目标显存 12–32 GB
- 浏览器零终端安装向导与离线聊天工作区
- OpenAI 兼容 API（127.0.0.1:8765/v1）接入编码工具
- 支持 2-GPU 张量并行、Vulkan 与实验性 AMD HIP 内核

## 适用场景

- 在没有网络的电脑上离线运行本地大模型对话
- 把本地模型接入 Cursor/Cline 等编码助手
- 在 12–16 GB 显存的消费级显卡上运行量化 MoE 模型
- 用浏览器界面做模型速度与显存诊断

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L5: YASAKANI is a fast local inference engine that runs **Qwen3.8-27B** and **Qwen4-35B-A3B** (plus experimentally **Ink
> L52: * **Multi-GPU (`TP=2`), V100 & Linux**: Select one GPU with `--device N` (#20), or split **Qwen3.8-27B** / **Inklin
> L56: You need 64-bit Windows 11, Python 3.10+, NVIDIA driver 580+, the Visual C++ 2015–2022 x64 runtime, and about 20 GB

## 星数曲线

```mermaid
xychart-beta
    title "yasakani-dev/yasakani 星数(近 11 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 162 --> 217
    line [166, 180, 183, 194, 204, 207, 208, 209, 211, 213, 213]
```

2026-12-05 166 → 2026-12-20 213（+47）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `bcae131cfddc` · [字段定义](../../DATASET.md)*
