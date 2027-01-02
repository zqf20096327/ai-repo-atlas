# AI-WorkDeck/aiworkdeck

⭐ 209 · JavaScript · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向法律与文档工作的开源 AI 文档工作台**

以 Electron 桌面应用形式提供的法律文档工作台：按 matter 组织案例文件，AI 修改以原生 Word tracked changes（w:ins/w:del）形式写入嵌入式 LibreOffice WASM 编辑器，经人工 Accept/Reject 后生效。通过本地回环 MCP 服务器（127.0.0.1:5269）对接 Claude Code、Grok Build、Codex 等外部 agent，agent 只提出修改建议、不直接写文件。每个结论可链接到源文档段落，版本历史由 Git 管理，支持插件 SDK、Skills 市场与自托管白标。免费社区版覆盖 Windows/macOS，AGPL-3.0-or-later 许可。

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

- AI 修改以原生 Word tracked changes 写入，经 Accept/Reject 人工确认
- 本地回环 MCP 服务器，外部 agent（Claude Code 等）通过 propose_revision 提议修改
- 结论锚定源文档段落，链接失效自动标记
- Git 版本历史、条款级文档对比与段落级溯源

## 适用场景

- 律师让 agent 对合同提出 redline 修改并逐条审阅接受
- 在案例文件中检索条款并引用出处
- 按 matter 管理数百份文档的版本与合并
- 自托管并使用自有品牌部署

## 场景标签

`OCR` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L66:  AI writes native tracked changes. Edits are made inside an embedded LibreOffice WASM editor and written as precise
> L81: AI WorkDeck runs a loopback-only Model Context Protocol server (`http://127.0.0.1:5269/mcp`). Your agent reads the 

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 194 --> 210
    line [195, 196, 198, 199, 200, 197, 199, 197, 198, 199, 204, 205, 206, 207, 208, 209, 209]
```

2026-12-04 195 → 2027-01-02 209（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `9303dd552a35` · [字段定义](../../DATASET.md)*
