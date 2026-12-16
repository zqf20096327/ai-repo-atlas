# liliu-z/stashbase

⭐ 1,514 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/liliu-z/stashbase) · [官网](https://stashbase.ai) · 个人维护

**本地优先的 AI 工作台：复用指令、模板与过往成果供 agent 使用**

开源桌面工作台（Electron/TypeScript），面向重复性工作（LinkedIn 帖子、客户更新等）：把指令、模板与历史成果存为本地 Markdown 文件，供 Claude、Codex、Antigravity 或内置 StashBase Agent 复用。支持在任意被编辑的 Markdown 文档中对每处改动逐条 Keep/Undo，提供项目模板 Gallery、关键词搜索与本地 PDF/Word 提取和 OCR。内置 Agent 通过托管网关接入模型并提供免费月度额度；亦可作为 MCP 服务器供外部客户端连接。提供 macOS/Windows/Linux 安装包及源码运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 指令/模板/历史成果以本地普通文件存储，可跨多个 agent 共享复用
- 对 AI 编辑的 Markdown 文档逐处 Keep/Undo 的 Review 机制
- 内置 StashBase Agent 作为无外部账号时的回退，提供免费月度额度
- 可作为 MCP 服务器接入外部客户端，读取/搜索/编辑项目文件

## 适用场景

- 不用每次向 AI 重新解释背景，复用指令和模板写 LinkedIn 帖子
- 把客户更新等重复性写作沉淀为可复用项目模板
- 让 agent 整理项目笔记并在 Review 中逐条审核改动

## 场景标签

`知识库管理` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: StashBase is a free, open-source desktop workspace for recurring work. Keep your
> L61: 2. **Choose an agent.** Select Claude, Codex, or Antigravity and complete setup
> L95: Agent conversations send your prompts and relevant context to model services.

## 星数曲线

```mermaid
xychart-beta
    title "liliu-z/stashbase 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1286 --> 1528
    line [1306, 1311, 1318, 1322, 1330, 1337, 1346, 1350, 1354, 1359, 1362, 1367, 1379, 1433, 1442, 1447, 1454, 1460, 1463, 1476, 1481, 1487, 1495, 1499, 1508]
```

2026-11-10 1,306 → 2026-12-16 1,508（+202）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a34644d499b8` · [字段定义](../../DATASET.md)*
