# liliu-z/stashbase

⭐ 1,538 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/liliu-z/stashbase) · [官网](https://stashbase.ai) · 个人维护

**本地优先的 AI 工作台：为重复性工作沉淀指令与模板供 agent 复用**

Electron 桌面应用，把指令、模板和历史产出保存在本地 Markdown 文件中，跨 Claude、Codex、Antigravity 及内置 StashBase Agent 共享项目上下文；内置 Chat 供 agent 起草内容，对 Markdown 编辑提供逐项 Keep/Undo 的 Review 流程，并通过 MCP 向外部客户端开放读取、搜索与编辑项目文件的能力。PDF/Word 提取与 OCR 在本地运行；agent 对话需使用现有 provider 账号或经托管网关（含免费月度额度）。macOS 12+/Windows 10+ 为主，Linux 为社区支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指令、模板与过往产出以普通本地文件保存，可审查和编辑
- 内置 StashBase Agent 作为无可 provider 账号时的回退，登录享免费月度额度
- 通过 MCP 设置向外部 agent 客户端开放项目文件的读取、搜索与编辑
- PDF/Word 文本提取与 OCR 本地运行，首次使用下载所需组件

## 适用场景

- 让 agent 基于既有模板起草 LinkedIn 帖子或客户更新
- 把重复工作的指令与风格沉淀为可复用模板
- 用本地文件集中管理并复用项目上下文给多个 agent

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L14: StashBase is a free, open-source desktop workspace for recurring work. Keep your
> L16: Claude, Codex, Antigravity, or StashBase Agent for LinkedIn posts, client
> L64:  built-in **StashBase Agent** is available as a fallback. Sign in to StashBase

## 星数曲线

```mermaid
xychart-beta
    title "liliu-z/stashbase 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 1317 --> 1558
    line [1337, 1346, 1350, 1354, 1359, 1362, 1367, 1379, 1433, 1442, 1447, 1454, 1460, 1463, 1476, 1481, 1487, 1495, 1499, 1508, 1514, 1527, 1530, 1532, 1538]
```

2026-11-15 1,337 → 2026-12-21 1,538（+201）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `f1bcf795c043` · [字段定义](../../DATASET.md)*
