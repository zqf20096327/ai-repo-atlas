# alesha-pro/Tundra

⭐ 515 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/alesha-pro/Tundra) · 个人维护

**面向 Ampere GPU 的本地 LLM 推理引擎**

Tundra 是针对 NVIDIA Ampere 架构（sm_86/sm_80）的本地 LLM 推理引擎，支持加载 GGUF/量化权重运行 MoE 与 VLM 模型，通过 WebUI 或 OpenAI/Anthropic 兼容 API 对外提供服务，支持工具调用、思考模式、prompt 缓存、视觉输入、多模型与 LoRA 适配器加载。提供 FROST 等多档量化/显存配置文件，可限制驻留显存的专家缓存并从 RAM/NVMe 流式加载。提供 Linux/Windows x86_64 预编译包，更新走内置 update 命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- OpenAI 与 Anthropic 兼容 API 及 WebUI，支持工具、思考、缓存与视觉
- FROST 多档权重/缓存配置文件，专家缓存显存上限控制
- 支持 RAM/NVMe 专家流式加载与多卡张量并行（--tp）
- 内置 stable/nightly 双通道 update 命令

## 适用场景

- 在单张 RTX 3090 上本地运行大上下文 MoE 模型
- 为本地应用提供 OpenAI 兼容的推理服务接口
- 在有限显存预算下调整权重/缓存/卸载策略

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3:  Ampere-first LLM inference engine.
> L16: - **Serve your apps.** Use the WebUI or OpenAI and Anthropic APIs with tools, thinking, prompt caching and vision o
> L44: Point your API client at `http://127.0.0.1:8080/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "alesha-pro/Tundra 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 510
    line [77, 380, 448, 471, 471]
```

2026-12-28 77 → 2027-01-02 471（+394）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `2560118bc431` · [字段定义](../../DATASET.md)*
