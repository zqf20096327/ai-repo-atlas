# Comfy-Org/comfy-skills

⭐ 294 · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Comfy-Org/comfy-skills) · 组织维护

**为 AI 编码 agent 提供 Comfy Cloud 图像/视频/音频/3D 生成技能与 MCP 连接**

该仓库托管三个 Claude Code 插件：comfy-cloud 打包托管 MCP 服务器与 Agent Skills，通过斜杠命令或自然语言触发图像、视频、音频、语音克隆、3D 生成及模型/节点/模板搜索，走 OAuth 登录 Comfy Cloud；comfy-sdk 仅提供 Comfy SDK 与 Router 的编码指导（单个 SKILL.md，无 MCP 服务器）；comfy-local 通过 uvx 启动 stdio comfy-mcp，驱动用户本机 ComfyUI 执行工作流。仓库同时是安装器与 MCP 服务器的单一来源，并给出技能编写规范：冻结稳定策略、运行时动态发现目录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- comfy-cloud 插件一步打包托管 MCP 连接与 Agent Skills（12 个技能，如 generate-image/generate-video/clone-voice）
- comfy-local 通过 comfy-mcp 驱动用户本机 ComfyUI 运行工作流
- comfy-sdk 技能可复制到 Cursor 规则或 AGENTS.md 使用
- 技能编写规则：稳定策略冻结、具体目录运行时通过工具发现

## 适用场景

- 在 Claude Code/Cowork 中用自然语言生成和编辑图像、视频、音频
- 用 agent 搜索 ComfyUI 模型、节点与工作流模板
- 通过本地 MCP 让 agent 操作自己的 ComfyUI 安装
- 基于 Comfy SDK 与 Router 构建应用时获取编码指导

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Home of **Comfy skills and plugins for AI coding agents**. **`comfy-cloud`** is the Agent Skills and MCP connection 
> L39: The **`comfy-local`** plugin connects Claude Code to `comfy-mcp`, the stdio MCP server that drives **your own** Com
> L116: `comfy-cloud` is the Comfy Cloud plugin (hosted MCP connector + Agent Skills, with slash commands kept for Cowork 

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-skills 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 271 --> 296
    line [273, 275, 279, 280, 284, 285, 286, 285, 286, 287, 288, 289, 290, 291, 292, 294, 294]
```

2026-12-02 273 → 2027-01-01 294（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `d2eff11e0f7b` · [字段定义](../../DATASET.md)*
