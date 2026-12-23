# AI-WorkDeck/aiworkdeck

⭐ 199 · JavaScript · AGPL-3.0 · 推送 2026-12-22 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向律师的 AI 文档工作台：AI 修订以 Word 修订痕迹落地**

为法律与文档密集型工作设计的桌面工作台，按案件（matter）组织文件。AI 编辑通过内嵌 LibreOffice WASM 编辑器写入真实的 w:ins/w:del 修订痕迹，需人工 Accept/Reject 才落盘；每条结论锚定来源出处，锚点失效自动标记；项目历史由 Git 支持，支持条款级文档比较与三方合并。内置仅回环地址的本地 MCP 服务器，Claude Code 等代理客户端可读取案卷并提出修订提案。桌面版提供 macOS/Windows 安装包，也可 Docker 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 编辑写入原生 Word 修订痕迹，提案需人工 Accept/Reject 后落盘
- 仅回环地址的本地 MCP 服务器，支持 Claude Code/Codex 等客户端接入
- 结论来源锚定与锚点变更检测的 Review Sources 面板
- Git 支持的版本时间线与条款级文档比较

## 适用场景

- 让 Claude Code 对合同提出修订提案并逐条审阅接受
- 将风险报告中的结论链接回案卷原文出处
- 用版本分支与条款级差异管理合同多轮修改
- 通过插件市场安装沙盒 Web 面板与工具扩展工作台

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L81: AI WorkDeck runs a loopback-only Model Context Protocol server (`http://127.0.0.1:5269/mcp`). Your agent reads the 
> L98: **Authenticated local demo (no model key or manual sign-in).** With Docker running, JDK 21, Maven 3, Node 20+, and 

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 187 --> 201
    line [188, 191, 190, 192, 193, 195, 196, 198, 199, 200, 197, 199, 197, 198, 199, 199]
```

2026-11-24 188 → 2026-12-23 199（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 low · 依据 README sha `803e314daf81` · [字段定义](../../DATASET.md)*
