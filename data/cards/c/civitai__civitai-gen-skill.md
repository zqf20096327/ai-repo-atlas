# civitai/civitai-gen-skill

⭐ 19 · JavaScript · MIT · 推送 2026-11-24 · [GitHub](https://github.com/civitai/civitai-gen-skill) · 组织维护

**让 AI Agent 通过 Civitai API 生成图像/视频/音频的技能**

以 AgentSkills 格式分发的 Node.js CLI 技能，零 npm 依赖，通过 Civitai 编排 Workflow API 生成图像（Flux.1 默认、img2img、LoRA 选择）、视频（11+ 引擎）、语音（含克隆）、音乐与转录，统一走 submit→poll→download 异步流程。支持批量、参数扫描与 0 消耗的成本预估；需 Node 18+ 与 CIVITAI_API_KEY。可在任意兼容 runtime（Claude Code、OpenClaw、Cursor 等）加载，另有运行 ComfyUI 工作流的配套技能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 统一 submit→poll→download 生命周期覆盖图像/视频/语音/音乐/转录五类生成
- runtime-agnostic：AgentSkills 格式分发，零 npm 依赖，仅需 Node.js 18+
- 批量批次、wildcard 展开与参数扫描；dry-run 成本预估 0 消耗
- 配套 civitai-comfy 技能可在 Civitai GPU 上运行任意 ComfyUI 工作流

## 适用场景

- 让 Claude Code 或 OpenClaw 在对话中直接生成图片和视频
- 批量跑 text-to-image 参数扫描实验并预估 buzz 消耗
- 为 agent 增加语音合成、克隆与转录能力
- 在 Civitai GPU 上按 API 格式运行自己的 ComfyUI 工作流

## 场景标签

`图像生成` `视频生成` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L6: An agent skill that generates images, videos, audio, and more through Civitai's orchestration Workflow API. Every ge
> L8: Works with any skills-compatible agent runtime (Claude Code, OpenClaw, Cursor, Codex, and others). It's a self-conta

## 星数曲线

```mermaid
xychart-beta
    title "civitai/civitai-gen-skill 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-27 19 → 2026-12-26 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `009e044d0be4` · [字段定义](../../DATASET.md)*
