# Dicklesworthstone/jeffreysprompts.com

⭐ 120 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/Dicklesworthstone/jeffreysprompts.com) · [官网](https://jeffreyspromptscom.vercel.app) · 个人维护

**面向 agent 编码用户的精选提示词目录网站与 CLI**

JeffreysPrompts.com 是一个提示词发现平台，收录源自 Jeffrey Emanuel 推文系列、经实际使用打磨的 agentic coding 提示词，分为四层：Web 应用（浏览、搜索、评分、分享、导出）、jfp CLI（JSON 输出、MCP server 模式、本地缓存）、共享核心包与进行中的 Rust 移植。提示词以 Markdown 或 Claude Code SKILL.md 格式导出，支持变量模板填充、篮子批量导出与分享链接（可设密码与过期）。CLI 免费功能覆盖公开目录的全部读取与导出，云同步、收藏等 Pro 功能需 $10/月订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提示词可导出为 Markdown 或 Claude Code SKILL.md
- jfp CLI 支持 JSON 输出、MCP server 模式与本地注册表缓存
- 篮子系统批量导出与可分享集合（最多 50 条，支持密码与过期）
- 跨平台单二进制 CLI（Linux/macOS/Windows，Bun 编译无运行时依赖）

## 适用场景

- 为 Claude Code / Codex CLI / Gemini CLI 挑选可复用的编码提示词
- 用 CLI 在终端里搜索并导出提示词供 agent 使用
- 把常用提示词打包成 SKILL.md 安装为技能

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: **A curated collection of battle-tested prompts for agentic coding**
> L20: JeffreysPrompts.com is a platform for discovering, copying, exporting, and operationalizing curated prompts for AI 

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/jeffreysprompts.com 星数(近 5 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-12-03", "2026-12-22", "2026-12-25"]
    y-axis "stars" 118 --> 122
    line [119, 120, 121, 120, 120]
```

2026-11-26 119 → 2026-12-25 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b0cc8468cfa8` · [字段定义](../../DATASET.md)*
