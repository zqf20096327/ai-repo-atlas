# AI-WorkDeck/aiworkdeck

⭐ 199 · JavaScript · AGPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/AI-WorkDeck/aiworkdeck) · [官网](https://workdeck.ai) · 组织维护 · 中文 README

**面向法律与文档工作的开源 AI 工作台**

将 IDE 式基础设施引入法律文档工作：按案件（matter）组织文件，AI 编辑以原生 Word 修订（w:ins/w:del）形式写入嵌入式 LibreOffice WASM 编辑器，不直接覆盖文件；结论通过引用锚定到原文段落，锚点失效自动标记；项目历史由 Git 管理，支持条款级文档对比与三方合并。内置仅回环地址的 MCP 服务器，供 Claude Code、Cursor 等客户端读取案卷并提交修订提案，经人工接受/拒绝后生效。提供桌面安装包、浏览器版与本地 Docker 演示。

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

- AI 编辑以字符级原生 Word 修订写入，不静默覆盖文件
- 本地 MCP 服务器（127.0.0.1:5269），外部客户端提案修订需人工接受/拒绝
- 引用锚定到源文档段落，自动标记失效锚点
- Git 历史与条款级合同对比、段落级出处合并

## 适用场景

- 起草与修订法律文书，逐条接受或拒绝 AI 修订
- 在案情报告中点击引用直接跳转到证据原文
- 分支、对比并合并多版合同草稿
- 通过 MCP 让编程代理读取案卷并提交 .docx 修订提案

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L8:  AI WorkDeck brings that infrastructure to legal and document-heavy work — organised by matter, every conclusion sou
> L39:  AI writes native tracked changes. Edits are diffed at character granularity inside an embedded LibreOffice WASM ed
> L119: The steward is **北京公富信息技术有限公司 (BEIJING GONG FU INFORMATION TECHNOLOGY LIMITED)**. The same entity operates the dom

## 星数曲线

```mermaid
xychart-beta
    title "AI-WorkDeck/aiworkdeck 星数(近 15 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-21", "2026-11-25", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 174 --> 201
    line [176, 178, 179, 186, 187, 188, 191, 190, 192, 193, 195, 196, 198, 199, 199]
```

2026-11-12 176 → 2026-12-11 199（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `8881b7536af4` · [字段定义](../../DATASET.md)*
