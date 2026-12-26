# SnowSky1/universal-imagegen-agent

⭐ 233 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/SnowSky1/universal-imagegen-agent) · [官网](https://snowsky1.github.io/open-source/#imagegen) · 个人维护 · 中文 README

**把图像生成/编辑/批处理接入命令行智能体的 CLI 与技能包**

提供 Node.js CLI、Python 客户端和可安装到智能体技能目录的 universal-imagegen 技能三种形态。核心机制是先生成 dry-run 预览（提示词、尺寸、张数、输出路径）再实际调用兼容 OpenAI Images API 的服务，支持单图生成、带参考图编辑、--mask 局部编辑和 JSONL 批处理（含重名冲突预检）。密钥通过环境变量或 .env 提供而不写入命令行；默认服务为 OpenAI Image API，自托管模型需自备兼容网关。源自 OpenAI Codex 的 imagegen 技能改造，Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- dry-run 预检机制：不调用生图服务即可预览命令与输出路径
- 支持生成、带参考图编辑、--mask 局部编辑与 JSONL 批处理
- Node.js CLI、Python 客户端与 agent 技能三种接入形态
- 机器可读 JSON 输出与退出码约定，便于程序集成

## 适用场景

- 让能运行命令的智能体（如 Codex）调用图像生成与编辑
- 批量生成多组不同提示词的图片并预先校验输出路径
- 通过 Python/Node 客户端在程序中接入图像生成服务

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: 把图像生成和编辑接入能运行命令的智能体。用一条命令检查提示词、画幅、张数和输出路径，再决定是否调用模型。可选 Node.js CLI、Python 客户端，或安装随附的 `universal-imagegen` 技能。
> L84: - 自托管 Qwen-Image 等模型需要提供兼容接口的网关，或另写适配器。当前未内置原生 Diffusers、ComfyUI 或 SGLang 推理。
> L173: 从 OpenAI Codex 的 `imagegen` 技能独立改造，保留其工作流、提示词范例和编辑约束。未修改的原始快照在 upstream/imagegen，改造记录见 NOTICE，许可证为 Apache 2.0。

## 星数曲线

```mermaid
xychart-beta
    title "SnowSky1/universal-imagegen-agent 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 232 --> 234
    line [233, 233]
```

2026-11-27 233 → 2026-12-26 233（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `55b25913f56a` · [字段定义](../../DATASET.md)*
