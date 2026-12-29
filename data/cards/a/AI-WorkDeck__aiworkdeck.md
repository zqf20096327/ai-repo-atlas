# AI-WorkDeck/aiworkdeck

⭐ 207 · JavaScript · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向律师的 AI 文档工作台：AI 修订以 Word 修订模式落地**

面向法律与文档密集工作的桌面工作台，按案件（matter）组织文档。关键机制：AI 编辑通过内嵌 LibreOffice WASM 编辑器写成原生 w:ins/w:del 修订标记，仅提议、经用户 Accept/Reject 后生效；每条结论锚定来源段落，锚点失效自动标记；Git 支撑版本历史与条款级对比。内置仅回环的本地 MCP 服务器供 Claude Code 等代理读取文档并提交结构化修订。AGPL-3.0，另有商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 编辑以原生 Word 修订（w:ins/w:del）呈现，须人工接受后才改动文件
- 本地回环 MCP 服务器 + stdio bridge，支持 Claude Code/Grok Build/Codex 等客户端
- 来源锚定：结论可点击跳转至证据段落，锚点变动自动标记
- Git 版本时间线与条款级对比、三方合并；插件/Skill 市场带 SDK

## 适用场景

- 让 AI 代理以修订模式起草或修改合同条款，律师逐条接受或拒绝
- 审查报告中的结论一键定位到案卷原文出处
- 管理多版本合同，查看条款级差异并合并
- 通过插件市场扩展技能或接入 iOS 伴侣App 上传现场材料

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L66:  AI writes native tracked changes. Edits are made inside an embedded LibreOffice WASM editor and written as precise
> L81: AI WorkDeck runs a loopback-only Model Context Protocol server (`http://127.0.0.1:5269/mcp`). Your agent reads the 

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 16 点)"
    x-axis ["2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 192 --> 208
    line [193, 195, 196, 198, 199, 200, 197, 199, 197, 198, 199, 204, 205, 206, 207, 207]
```

2026-11-30 193 → 2026-12-29 207（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `6109bfb32d26` · [字段定义](../../DATASET.md)*
