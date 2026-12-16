# Oleafly/Oleafly

⭐ 1,420 · TypeScript · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/Oleafly/Oleafly) · [官网](https://oleafly.com) · 组织维护

**面向科研写作的开源 LaTeX/Typst/Markdown 协作编辑器**

开源科研写作工作区，含桌面应用（macOS/Windows/Linux）、实验室自托管的实时协作服务器、CLI 工具与浏览器视图。支持 LaTeX/Typst/Markdown 编译（内置 Tectonic、Typst、Pandoc），每个项目为 Git 仓库并自动存档检查点；提供 1,700+ 模板、Zotero 引用、五个学术检索源、Preflight 提交前检查。AI 部分：可选接入 Claude Code、Codex 等 15 个 CLI agent 或任意本地/托管模型，每次改动以可审阅的 diff 呈现；文献综述等 Research Tasks 为实验特性且默认关闭。服务器为单个 Rust 二进制，使用 SQLite。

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

- 实时协作：共享光标、评论、聊天、修订追踪与离线合并，服务器一条命令安装
- Claude Code、Codex 等 15 个 agent 在项目内工作，每次改动均为可审阅 diff
- 编译零配置（Tectonic/Typst/Pandoc 内置），兼容完整 TeX 发行版
- Preflight 检查断引用、缺图、盲审泄露与 PDF/UA

## 适用场景

- 实验室自建服务器供多人实时协作写论文
- 从 Overleaf 导入项目并保持双向 Git 同步
- 让 AI agent 在项目内执行文献综述或修改稿任务
- 提交前检查盲审泄露与无障碍问题

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L15: **A live collaborative LaTeX, Typst & Markdown editor for research.**
> L17: Oleafly is a free, open-source workspace for scientific research writing. It includes a desktop agentic development
> L46: - Claude Code, Codex and 13 more agents work inside your project, or connect any model, local ones included. AI is 

## 星数曲线

```mermaid
xychart-beta
    title "Oleafly/Oleafly 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1206 --> 1439
    line [1225, 1232, 1238, 1251, 1253, 1263, 1277, 1284, 1300, 1307, 1312, 1318, 1327, 1339, 1349, 1354, 1363, 1366, 1368, 1373, 1396, 1398, 1404, 1406, 1408, 1420]
```

2026-11-17 1,225 → 2026-12-16 1,420（+195）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `16411c30ac83` · [字段定义](../../DATASET.md)*
