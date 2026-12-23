# Comfy-Org/comfy-skills

⭐ 289 · MIT · 推送 2026-12-16 · [GitHub](https://github.com/Comfy-Org/comfy-skills) · 组织维护

**为 AI 编码 agent 提供生成图像/视频/音频/3D 的技能与 MCP 连接**

本仓库是 Comfy 官方维护的 agent 技能与插件合集，含三个 Claude Code 插件：comfy-cloud 通过托管 MCP 服务器生成图像、视频、音频、3D 并搜索模型/节点/模板；comfy-sdk 提供基于 Comfy SDK 与 Router 构建应用的指导文件；comfy-local 经 stdio MCP 驱动用户本地 ComfyUI 安装。安装走 /plugin marketplace 命令；comfy-local 依赖 uv（uvx）与 comfy-cli，comfy-mcp 按 PyPI 版本区间锁定；旧版 skills/ 平铺布局已被弃用冻结。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- comfy-cloud 插件捆绑托管 MCP 连接与 Agent Skills，OAuth 登录后可用
- 12 个技能覆盖图像/视频/音频生成、语音克隆、3D 生成、背景移除、放大与模型/节点/模板搜索
- comfy-local 通过 uvx 按需启动 comfy-mcp，驱动用户自己的 ComfyUI 安装
- 编写规范要求技能分层：稳定方法可冻结，具体目录项运行时发现

## 适用场景

- 在 Claude Code/Cowork/chat 中用斜杠命令或自然语言生成图像与视频
- 让 agent 基于本地 ComfyUI 工作流生成内容
- 参照 SKILL.md 指南开发基于 Comfy SDK 的应用

## 场景标签

`图像生成` `语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Home of **Comfy skills and plugins for AI coding agents**. **`comfy-cloud`** is the Agent Skills and MCP connection 
> L11: The **`comfy-cloud`** plugin bundles the Comfy Cloud MCP connection **and** Agent Skills in one step. The same plug
> L46: It launches `comfy-mcp` on demand via `uvx`, so it needs `uv` (for `uvx`) and a `comfy-cli` at or above the minimum

## 星数曲线

```mermaid
xychart-beta
    title "Comfy-Org/comfy-skills 星数(近 17 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 263 --> 291
    line [265, 266, 270, 271, 273, 275, 279, 280, 284, 285, 286, 285, 286, 287, 288, 289, 289]
```

2026-11-24 265 → 2026-12-23 289（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `6913df62637d` · [字段定义](../../DATASET.md)*
