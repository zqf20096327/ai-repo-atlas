# AI-WorkDeck/aiworkdeck

⭐ 196 · JavaScript · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://www.aiworkdeck.com) · 组织维护 · 中文 README

**面向法律与文档工作的开源 AI 工作台**

以 Electron 桌面应用形态提供，按案件（matter）组织文件，内嵌 LibreOffice WASM 编辑器；AI 修订以 Word 原生 tracked changes（w:ins/w:del）写入，结论通过 Review Sources 面板锚定到原文段落，版本管理基于 Git 并支持条款级对比。通过本地回环 MCP 服务器（127.0.0.1:5269）供 Claude Code、Cursor 等 MCP 客户端提出 .docx 修订建议，由人工 Accept/Reject。提供免费社区版（Windows/macOS），另有浏览器试用与 Docker 演示镜像；插件市场支持 Web/Java 插件与 Skills，采用 AGPL-3.0 并提供商业许可。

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

- AI 编辑以 Word 原生 tracked changes 写入，字符级 diff，不静默覆盖文件
- 本地回环 MCP 服务器，外部 agent 可提议 .docx 修订并由人工审阅
- 结论锚定源文档段落，锚点失效自动标记；Git 支持的版本历史与条款级对比
- 插件市场支持 Web/Java 插件与 Skills，作者可获 70% 销售分成

## 适用场景

- 律师起草诉状、合同等文书并由 AI 提出可逐条审阅的修订
- 报告中的每个结论点击即可跳转到案卷原文出处
- 合同多版本分支管理与条款级差异合并
- 通过 MCP 让已有编码 agent 读取案卷并提议文档修改

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L54: AI WorkDeck runs a loopback-only Model Context Protocol server (`http://127.0.0.1:5269/mcp`) so your existing codin
> L90: - **Run from source:** Getting started · Architecture. The contributor stack uses JDK 21, Maven, Node/npm and Postg

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 15 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07"]
    y-axis "stars" 160 --> 199
    line [163, 170, 174, 176, 178, 179, 186, 187, 188, 191, 190, 192, 193, 195, 196]
```

2026-11-07 163 → 2026-12-07 196（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `2612827794e7` · [字段定义](../../DATASET.md)*
