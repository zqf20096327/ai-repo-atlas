# desplega-ai/ai-toolbox

⭐ 38 · TypeScript · 推送 2026-12-04 · [GitHub](https://github.com/desplega-ai/ai-toolbox) · [官网](https://desplega.ai) · 组织维护

**面向 agent 开发者的 AI 开发工具与 Claude Code 插件集合**

desplega.ai 维护的 monorepo，含 18 个独立工具：跟踪 AI 与人类代码贡献的 ai-tracker、带语义搜索的个人知识管理 brain、Claude Code 通知/菜单栏费用追踪等周边工具、用量分析 SDK cc-what、URL 截图服务等；另提供两个 Claude Code 插件（base 研究规划实现流程、file-review 行内评论），通过 plugin marketplace 或 claude 命令安装。各工具独立 README，Python 用 uv/uvx，TypeScript 用 bun/pnpm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个独立子目录工具，各自带 README
- Claude Code 插件市场一键安装（desplega 与 file-review）
- cc-what 提供 Claude Code 用量、每日统计与按模型成本分解
- brain 提供语义搜索的笔记管理

## 适用场景

- 统计仓库中 AI 与人类的代码贡献占比
- 分析个人 Claude Code 用量与成本
- 在 Claude Code 中加入研究-规划-实现的插件流程
- 本地语义搜索个人笔记

## 场景标签

`编码 Agent` `知识库管理` · 领域:编码与开发

## 证据(README 行号)

> L3: Monorepo of AI and developer tools by desplega.ai. Each subdirectory is a standalone tool with its own README.
> L34: ## Claude Plugins
> L54: |`desplega`|Base agentic coding patterns (research, planning, implementation)|

## 星数曲线

```mermaid
xychart-beta
    title "desplega-ai/ai-toolbox 星数(近 3 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-12-07"]
    y-axis "stars" 35 --> 39
    line [36, 38, 38]
```

2026-11-07 36 → 2026-12-07 38（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `8600e6497db0` · [字段定义](../../DATASET.md)*
