# dream-num/univer-cli

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dream-num/univer-cli) · [官网](https://univer.ai) · 组织维护

**为 AI agent 提供本地 Office 命令行工具：创建编辑表格/文档/幻灯片等**

基于 Univer SDK 构建的本地优先 Office CLI，供支持 Agent Skills 的 agent 安装调用，创建、编辑、检查表格（Sheet）、文档（Doc）、幻灯片（Slide）、多维表（Base）与画布（Board），并可导入导出 Excel/Word/PowerPoint/CSV 等格式。所有修改保存在隔离的 Worktree 草稿中，通过截图、layout lint、结构化读取验证后返回本地 Viewer URL，由用户显式决定合并、修改或丢弃。需要 Node.js 24+；截图、PDF 打印与布局检查需要 Chrome/Chromium/Edge。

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

- 通过 npx skills add 安装官方 Agent Skill，agent 自动选择子 Skill 调用 CLI
- 隔离 Worktree 草稿 + Viewer 只读 View/Compare 模式，用户显式合并或丢弃变更
- 支持五种内容类型共存的 .univer 文件及跨 Unit 引用
- 提供 lint、screenshot、print-pdf、export 等命令做验证与交付

## 适用场景

- 让 agent 从大纲生成演示文稿并做版式检查
- 用自然语言描述生成带公式和图表的电子表格
- 导入已有 Excel/Word/PPT 文件由 agent 修改后导出
- 在本地环境审查并合并 agent 的文档修改

## 场景标签

`文档解析` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L7: Agent Skill
> L12: Univer CLI is a local-first Office CLI for agents. Install the official `univer-cli` Skill, describe the result you

## 星数曲线

```mermaid
xychart-beta
    title "dream-num/univer-cli 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-10", "2027-01-01"]
    y-axis "stars" 22 --> 25
    line [24, 23, 23]
```

2026-12-02 24 → 2027-01-01 23（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `aca354970ef2` · [字段定义](../../DATASET.md)*
