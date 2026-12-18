# AI-WorkDeck/aiworkdeck

⭐ 199 · JavaScript · AGPL-3.0 · 推送 2026-12-17 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向律师与法律文档工作的开源 AI 工作台**

将 IDE 式工作流（文件、编辑、搜索、版本、AI）组织到法律事务（matter）中的桌面应用：AI 编辑以原生 Word 修订（w:ins/w:del）写入，内嵌 LibreOffice WASM 编辑器，结论通过 Sources 面板锚定到原文并自动标记失效锚点，项目历史由 Git 支撑并支持条款级对比。外部 agent（Claude Code 等）经本地 MCP 服务器读取案卷、提出修订，由用户 Accept/Reject 后才落盘。提供 macOS/Windows 安装包、浏览器试用与本地演示。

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

- AI 修改以原生 Word tracked changes 写入，不静默覆盖文件
- 本地 loopback MCP 服务器，agent 只提议、用户 Accept/Reject 后生效
- 结论锚定来源的 Review Sources 面板，失效锚点自动标记
- Git 版本历史、条款级对比与插件/Skill 市场

## 适用场景

- 让 Claude Code 读取案卷并起草合同修订意见
- 审查每条 AI 结论对应的原文出处
- 管理数百份案件文档的版本与条款差异
- 通过插件和 Skills 沉淀可复用的法律工作流

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L62:  AI writes native tracked changes. Edits are made inside an embedded LibreOffice WASM editor and written as precise
> L79:  Local MCP Document Execution: MCP clients propose structured revisions to AI WorkDeck, which validates unique matc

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `5e6e5a0dcbb9` · [字段定义](../../DATASET.md)*
