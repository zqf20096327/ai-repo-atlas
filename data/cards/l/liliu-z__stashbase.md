# liliu-z/stashbase

⭐ 1,460 · TypeScript · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/liliu-z/stashbase) · [官网](https://stashbase.ai) · 个人维护

**本地文件工作区：给 AI agent 复用指令与模板**

面向重复性工作的开源桌面工作区（Electron 应用），把指令、模板与过往工作保存在本地 Markdown 文件中，供 Claude、Codex、Antigravity 及内置 StashBase Agent 复用生成 LinkedIn 帖子、客户更新等内容。支持 inline 逐条保留/撤销 agent 编辑、本地 PDF/Word 提取与 OCR、语义搜索（需自备 OpenAI/OpenRouter key），并可作为 MCP 服务器供外部客户端读取项目文件。macOS/Windows 提供安装包，Linux 社区支持，可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指令、模板与过往工作保存在本地文件，跨 Claude/Codex/Antigravity 共享
- 内置 StashBase Agent 作为无可选 provider 时的后备，登录可得免费月度额度
- Review 视图对 Markdown 编辑逐条 Keep/Undo
- 支持外部 MCP 客户端连接读取、搜索、编辑项目文件

## 适用场景

- 用既有模板让 agent 快速产出 LinkedIn 帖子或客户更新
- 让 agent 代为整理项目笔记并逐条审核修改
- 本地管理可复用的工作素材库并跨多个 coding agent 共享上下文

## 场景标签

`知识库管理` `语义搜索` `OCR` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: StashBase is a free, open-source desktop workspace for recurring work. Keep your
> L61: 2. **Choose an agent.** Select Claude, Codex, or Antigravity and complete setup
> L111: Agents in the built-in Chat connect to StashBase's tools automatically.

## 星数曲线

```mermaid
xychart-beta
    title "liliu-z/stashbase 星数(近 26 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1110 --> 1491
    line [1178, 1185, 1199, 1209, 1222, 1227, 1141, 1294, 1306, 1311, 1318, 1322, 1330, 1337, 1346, 1350, 1354, 1359, 1362, 1367, 1379, 1433, 1442, 1447, 1454, 1460]
```

2026-10-28 1,178 → 2026-12-07 1,460（+282）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `833669daec60` · [字段定义](../../DATASET.md)*
