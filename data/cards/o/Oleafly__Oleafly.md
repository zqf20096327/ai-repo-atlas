# Oleafly/Oleafly

⭐ 1,373 · TypeScript · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Oleafly/Oleafly) · [官网](https://oleafly.com) · 组织维护 · 中文 README

**面向科研写作者的 LaTeX/Typst 协作编辑器，可接入 AI agent**

一个开源的科研写作工作台，包含三部分：macOS/Windows/Linux 桌面 IDE、实验室自托管的实时协作服务器（单 Rust 二进制 + SQLite，支持 OIDC 登录与 S3 存储）、以及提供 check/lint/mcp/ask 等子命令的 CLI。内置 Tectonic/Typst/Pandoc 编译，项目以 Git 仓库管理并自动快照；提供 1,700+ 模板、Zotero 引用、多学术数据库检索与 Preflight 检查。AI 部分为可选：可从目录选择 Claude Code、Codex 等 16 种 CLI agent 或连接本地模型，每次编辑以 diff 形式供审阅；文献综述等 Research Tasks 为实验性功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自托管协作服务器：一条命令安装，支持共享光标、评论、聊天与角色权限
- 接入 16 种 CLI agent 与任意 OpenAI 兼容端点或本地模型，AI 编辑以 diff 审阅
- 每个项目为 Git 仓库，编译后自动生成检查点，支持离线合并
- 1,700+ 模板、Zotero 引用与 arXiv/PubMed 等学术检索

## 适用场景

- 实验室自建 LaTeX 协作平台替代在线服务
- 多人实时协作撰写论文并管理版本历史
- 让 AI agent 在项目内做修订或文献综述（实验性）
- 从 Overleaf 或 arXiv 导入项目本地编译

## 场景标签

`科研工具` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: **A live collaborative LaTeX, Typst & Markdown editor for research.**
> L46: - Claude Code, Codex and 13 more agents work inside your project, or connect any model, local ones included. AI is 

## 星数曲线

```mermaid
xychart-beta
    title "Oleafly/Oleafly 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1097 --> 1392
    line [1121, 1156, 1169, 1175, 1191, 1200, 1211, 1225, 1232, 1238, 1251, 1253, 1263, 1277, 1284, 1300, 1307, 1312, 1318, 1327, 1339, 1349, 1354, 1363, 1366, 1368, 1368]
```

2026-11-08 1,121 → 2026-12-08 1,368（+247）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `88fcea68deda` · [字段定义](../../DATASET.md)*
