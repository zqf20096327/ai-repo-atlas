# Dicklesworthstone/jeffreysprompts.com

⭐ 121 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/Dicklesworthstone/jeffreysprompts.com) · [官网](https://jeffreyspromptscom.vercel.app) · 个人维护

**面向 agentic coding 的提示词编目站：浏览、复制、导出为 Claude Code skills**

由 Jeffrey Emanuel 系列提示词整理而成的编目平台，分四层：Next.js Web 应用（浏览、搜索、评分、分享、篮子批量导出）、jfp CLI（JSON 输出、模糊搜索、MCP server 模式、Bun 编译单二进制）、共享核心包与进行中的 Rust 移植。提示词带使用说明、模板变量与 SKILL.md 导出；CLI 免费命令覆盖公共目录，Pro 订阅（$10/月）才可登录同步私有/收藏数据。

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

- Web 应用支持提示词篮子批量导出为 Markdown 或 Claude Code SKILL.md
- jfp CLI 提供每命令 JSON 输出与 MCP server 模式（jfp serve）
- 本地 Markdown 提示词目录（~/.config/jfp/local/）支持模板变量渲染
- Bun 编译单二进制，跨 Linux/macOS/Windows，无运行时依赖

## 适用场景

- 为 Claude Code/Codex CLI/Gemini CLI 查找并安装现成提示词
- 把提示词组合成多步骤 workflow 并分享链接
- 通过 MCP server 把目录接入支持 prompt picker 的工具

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L20: JeffreysPrompts.com is a platform for discovering, copying, exporting, and operationalizing curated prompts for AI 
> L22: At the repo level, it's four closely related layers:
> L44: These prompts come from Jeffrey Emanuel's "My Favorite Prompts" series on Twitter. They're battle-tested patterns r

## 星数曲线

```mermaid
xychart-beta
    title "Dicklesworthstone/jeffreysprompts.com 星数(近 5 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-27", "2026-12-03", "2026-12-07"]
    y-axis "stars" 117 --> 122
    line [118, 119, 120, 121, 121]
```

2026-11-07 118 → 2026-12-07 121（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e31a7a8ff60b` · [字段定义](../../DATASET.md)*
