# nodetool-ai/nodetool

⭐ 677 · TypeScript · AGPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/nodetool-ai/nodetool) · [官网](https://nodetool.ai/) · 组织维护 · 中文 README

**开源 AI 创作工作室：一句话生成短片并节点化编排**

NodeTool 是面向 macOS、Windows、Linux 的开源 AI 创作工作室，围绕可编辑节点图组织工作流：Agent 根据一句话生成故事板、角色、分镜与剪辑成片。提供七个编辑器（故事板、剧本、时间线、草图、3D、游戏、节点图），Agent 以工具形式调用各编辑器操作。运行方式包括本地模型、自有 API key 或登录 ChatGPT/Claude/Gemini 订阅计划；支持 MCP 暴露工具、内置向量存储文档检索、TypeScript/Python 自定义节点、Docker 自托管。许可为 AGPL v3；Cloud 版处于 alpha。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一句话生成故事板、分镜静帧与视频剪辑，按镜头批准后才生成视频
- 节点工作流支持类型化端口、运行时失效标记与重复运行
- 通过 MCP 将工具暴露给 Claude Desktop/Claude Code/Codex 等外部 agent
- 支持 OpenAI、Anthropic、Gemini、FAL、KIE、Replicate、ElevenLabs、HuggingFace 及 Ollama/MLX/GGUF 本地运行

## 适用场景

- 从一句话剧本生成带分镜与配音的短片
- 搭建可复用的多模态图像/视频/音频生成工作流
- 用自有 API key 或订阅计划控制生成成本
- 自托管部署并租用 GPU worker 扩展工作流

## 场景标签

`工作流自动化` `图像生成` `视频生成` `多模态` · 领域:效率与自动化

## 证据(README 行号)

> L13: **The open-source AI studio you actually control.** Storyboard, generate, and
> L65: Underneath, a planner turns an objective into a DAG of steps, executors walk it

## 星数曲线

```mermaid
xychart-beta
    title "nodetool-ai/nodetool 星数(近 25 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 578 --> 686
    line [602, 604, 587, 617, 627, 628, 630, 633, 635, 637, 640, 643, 644, 645, 648, 649, 652, 655, 659, 664, 666, 669, 673, 674, 677]
```

2026-11-01 602 → 2026-12-04 677（+75）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `b3cbc8026525` · [字段定义](../../DATASET.md)*
