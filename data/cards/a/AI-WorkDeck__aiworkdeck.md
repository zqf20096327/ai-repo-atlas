# AI-WorkDeck/aiworkdeck

⭐ 198 · JavaScript · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向律师的法律文档 AI 工作台，AI 修改以 Word 修订呈现**

以 Electron 桌面应用交付的开源法律文档工作区：按 matter 组织 .docx 案卷，AI 编辑通过内嵌 LibreOffice WASM 写入原生 Word 修订（w:ins/w:del），每项修改需人工 Accept/Reject 才落盘；结论以引用锚定到源文段落，项目历史由 Git 管理并支持条款级比对。本地运行回环 MCP 服务器，Claude Code 等外部 agent 经其提出修改提案。桌面版提供 Windows/macOS 安装包与浏览器试用，社区版免费（AGPL-3.0，另有商业许可），界面含简体中文。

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

- 本地回环 MCP 服务器，外部 agent 提案、人工 Accept/Reject 后写入 Word 原生修订
- 结论引用锚定源文段落，锚点变动自动标记
- Git 支持的版本历史与条款级文档比对
- Skills/插件市场与插件 SDK，界面含 20 种语言

## 适用场景

- 让 Claude Code 直接对供应合同提出修订建议并逐条审阅
- 在违约风险报告中点击引用跳转到案卷原文佐证
- 分支协议版本、查看条款差异并合并，告别 Final_v7 文件名
- 通过 iOS 伴侣按日期归档现场照片与录音

## 场景标签

 · 领域:法律/文档管理

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L66:  AI writes native tracked changes. Edits are made inside an embedded LibreOffice WASM editor and written as precise
> L81: AI WorkDeck runs a loopback-only Model Context Protocol server (`http://127.0.0.1:5269/mcp`). Your agent reads the 

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21"]
    y-axis "stars" 187 --> 201
    line [188, 191, 190, 192, 193, 195, 196, 198, 199, 200, 197, 199, 197, 198]
```

2026-11-22 188 → 2026-12-21 198（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `4b1ecb6431d1` · [字段定义](../../DATASET.md)*
