# HadronML/Vtrino-Engine

⭐ 4 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/HadronML/Vtrino-Engine) · [官网](https://huggingface.co/HadronML/Vtrino-V1-Flash) · 个人维护

**在消费级 GPU 与 Apple Silicon 本地运行 Vtrino-V1-Flash 模型的推理引擎**

vtrino-engine 是专为 HadronML/Vtrino-V1-Flash（48 层、512 专家 NVFP4 MoE、262k 上下文）打造的本地推理引擎，面向消费级 NVIDIA GPU（8/12 GB+ VRAM）与 32 GB+ 统一内存的 Apple Silicon Mac。提供三个 CLI 命令：终端聊天、自动配置的本地 API 服务器与全参数可控服务器；下载前自动检测硬件并校验 RAM/VRAM/磁盘，模型文件经 SHA-256 校验。内核机制包括 P2PR 专家路由、DFlash2 投机解码、压缩 KV 缓存与多轮 KV 复用；`--fast` 与 `--non-routed-nvfp4` 预设以牺牲输出质量换取速度，且尚未在 DeepSWE 上评估。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三命令 CLI：vtrino chat 终端聊天、vtrino run 自动 API 服务器、vtrino serve 全参数服务器
- 同时提供 OpenAI (/v1/chat/completions) 与 Anthropic (/v1/messages) 兼容端点，可接入 Claude Code 与 OpenAI SDK
- P2PR 专家路由 + 两级专家驻留（VRAM/主机内存/NVMe）、DFlash2 投机解码（块大小 4）
- 模型下载前预检硬件与磁盘，SHA-256 完整性校验，支持增量同步

## 适用场景

- 在没有云端的本地工作站上运行 Vtrino-V1-Flash 进行对话
- 通过本地 API 端点接入 Claude Code 或 OpenAI SDK 的自定义 agent
- 在 8–12 GB VRAM 的消费级 GPU 上以量化预设运行模型
- 用 vtrino serve 固定全部参数做可复现的基准测试

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L7: **Dedicated local inference engine for `HadronML/Vtrino-V1-Flash` on consumer NVIDIA GPUs (8 GB+ VRAM) and Apple Sil
> L13: `vtrino-engine` brings a 48-layer, 512-expert NVFP4 Mixture-of-Experts model with a **262k context window** to loca
> L22: - **Dual API Compatibility**: Serves both OpenAI (`/v1/chat/completions`, `/v1/models`) and Anthropic (`/v1/message

## 星数曲线

```mermaid
xychart-beta
    title "HadronML/Vtrino-Engine 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cee3c214c1c4` · [字段定义](../../DATASET.md)*
