# AI-WorkDeck/aiworkdeck

⭐ 199 · JavaScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向律师的开源 AI 文档工作台：AI 修改以 Word 修订呈现**

为法律与文档密集工作设计的开源桌面工作台：按 matter（案件）组织文件，AI 对 .docx 的编辑以原生 Word 修订（w:ins/w:del）呈现，需人工 Accept/Reject 才落盘；结论通过 Review Sources 面板锚定到原文段落；项目历史由 Git 管理，支持分支与段落级三方合并。内置回环 MCP 服务器，Claude Code、Grok Build、Codex 等客户端经本地 MCP 读取案卷并提交修订提案。含插件 SDK、Skill 与应用市场，界面支持 20 种语言，社区版免费，AGPL-3.0 许可并提供商业许可。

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

- AI 编辑以原生 Word 修订写入，人工 Accept/Reject 后生效
- 回环 MCP 服务器（127.0.0.1:5269），agent 只提案、不直接改文件
- 结论引用锚定原文段落，锚点失效自动标记
- Git 版本历史与段落级文档合并

## 适用场景

- 让 Claude Code 阅读案卷并对合同提出带理由的修订建议
- 审查风险报告时点击引用跳转到支持原文
- 用分支与段落级比较管理合同多版本起草

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L62:  AI writes native tracked changes. Edits are made inside an embedded LibreOffice WASM editor and written as precise
> L77: AI WorkDeck runs a loopback-only Model Context Protocol server (`http://127.0.0.1:5269/mcp`). Your agent reads the 

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 14 点)"
    x-axis ["2026-11-19", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 186 --> 201
    line [187, 188, 191, 190, 192, 193, 195, 196, 198, 199, 200, 197, 199, 199]
```

2026-11-19 187 → 2026-12-18 199（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `5be4cfc26788` · [字段定义](../../DATASET.md)*
