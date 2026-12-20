# dream-num/univer-cli

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/dream-num/univer-cli) · [官网](https://univer.ai) · 组织维护 · 中文 README

**给 AI agent 的本地 Office 命令行工具：创建编辑电子表格/文档/幻灯片**

基于 Univer Office SDK 组装的本地优先 CLI，供支持 Agent Skills 的 agent 安装官方 Skill 后使用，用于创建、编辑、检查与交付 Sheet、Doc、Slide、Base、Board 五类内容，并可导入导出 Excel/Word/PowerPoint/CSV 等格式。所有写入保存在隔离的 Worktree 草稿中，agent 通过 Univer Facade 编辑、读回存储模型、截图与布局 lint 验证，最后返回本地 Viewer URL，由用户决定合并、修改或丢弃。要求 Node.js 24+ 与 npm/npx；截图、PDF 打印与布局 lint 需 Chrome/Chromium/Edge；execute 运行受信 JavaScript，非不可信代码沙箱；Board 暂不支持文件导入导出。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类内容统一存于 .univer 文件，跨 Unit 引用
- 隔离 Worktree 草稿 + Viewer/Compare 审阅与合并流程
- 截图、PDF 打印、布局 lint 等视觉验证能力
- 基于 SQLite 的文件格式，含备份与原子升级机制

## 适用场景

- 让 agent 从大纲或数据生成带公式与图表的电子表格
- 批量导入并编辑现有 Excel/Word/PowerPoint 文件后导出
- 通过 Viewer URL 人工审阅并合并 agent 的文档修改
- 对幻灯片与画布做布局 lint 与溢出/重叠检测

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: > Give agents a local command-line workspace for creating, editing, inspecting, and delivering spreadsheets, documen
> L12: Univer CLI is a local-first Office CLI for agents. Install the official `univer-cli` Skill, describe the result you
> L136: - An agent that supports Agent Skills, plus Node.js 24.0 or later and npm/npx.

## 星数曲线

```mermaid
xychart-beta
    title "dream-num/univer-cli 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-25", "2026-12-10", "2026-12-20"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 23, 23]
```

2026-11-21 22 → 2026-12-20 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `8c4f56b2aa0d` · [字段定义](../../DATASET.md)*
