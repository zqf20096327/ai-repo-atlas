# AI-WorkDeck/aiworkdeck

⭐ 206 · JavaScript · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向律师的开源 AI 文档工作台：AI 修改以 Word 修订呈现**

以 Electron 桌面应用形式交付的法律/文档工作台，按 matter 组织案件文件：内嵌 LibreOffice WASM 编辑器中由 AI 写入原生 w:ins/w:del 修订标记，结论锚定来源并自动标记失效锚点，项目历史由 Git 管理、支持条款级对比与三方合并。本地运行回环 MCP 服务器，外部 agent（Claude Code 等）读取案件并提出结构化修订，经人工 Accept/Reject 后落盘为 Word 修订。插件以沙箱 Web/Java 形式经 marketplace 分发。AGPL-3.0-or-later，另有商业许可。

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

- AI 修改以原生 Word 修订写入，提案需人工 Accept/Reject 才生效
- 本地回环 MCP 服务器（127.0.0.1:5269），agent 只提案不直接写文件
- 结论来源锚定与 Git 版本历史、条款级文档对比
- Skills/插件/MCP 服务器 marketplace，iOS 伴侣采集现场照片录音

## 适用场景

- 审阅合同修订草案并逐条接受或拒绝 AI 红线
- 在案件卷宗中检索、总结文件并核对期限与义务
- 以 Git 管理协议版本并做条款级差异比对

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L66:  AI writes native tracked changes. Edits are made inside an embedded LibreOffice WASM editor and written as precise
> L132: AI WorkDeck is an open-source exploration rooted in day-to-day legal work, developed outside working hours with te

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 15 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 189 --> 206
    line [190, 192, 193, 195, 196, 198, 199, 200, 197, 199, 197, 198, 199, 204, 205]
```

2026-11-27 190 → 2026-12-26 205（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `df48d2b6dc6f` · [字段定义](../../DATASET.md)*
