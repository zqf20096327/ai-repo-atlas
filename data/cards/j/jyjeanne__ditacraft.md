# jyjeanne/ditacraft

⭐ 19 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/jyjeanne/ditacraft) · [官网](https://marketplace.visualstudio.com/items?itemName=JeremyJeanne.ditacraft) · 个人维护

**面向技术写作者的 VS Code DITA 编辑与发布扩展**

VS Code 扩展，覆盖 DITA 内容编辑与发布全流程：LSP 语言服务器提供校验、导航、重构与 12 种快速修复；可视化编辑器以最小文本编辑方式同步页面与 XML；13 阶段验证管线支持 DITA 1.2/1.3/2.0 与 DITAVAL 过滤；一键集成 DITA-OT 发布 HTML5/PDF/EPUB。AI 部分包括 @ditacraft 聊天参与者、AI 快速修复与补全、地图重构（后端可选 Copilot、Anthropic、OpenAI、Ollama），并提供 MCP server 供外部 AI agent 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LSP 服务器独立进程运行，含 43 条 DITA 规则与 DITA 1.3 一致性测试
- 可视化编辑器每次改动为最小 XML 文本编辑，保持 Git diff 干净
- AI 功能支持 GitHub Copilot、Anthropic、OpenAI、Ollama 多后端
- 内置 MCP server 供 opencode、Claude Desktop、Cursor、Continue 接入

## 适用场景

- 在 VS Code 中编写、校验并发布 DITA 技术文档到多种格式
- 通过可视化编辑器以页面方式编辑 DITA topic 与 map
- 用 AI 解释校验错误、生成修复建议、发现内容复用机会
- 让外部 AI agent 通过 MCP server 操作 DITA 工作区

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L10: DITA Craft is a comprehensive Visual Studio Code extension for editing and publishing DITA (Darwin Information Typi
> L113: 🤖 **AI-Powered Features** - `@ditacraft` chat participant, AI Quick Fix, AI Completion, map restructuring (Copilot
> L114: 🔌 **MCP Server** - Model Context Protocol server for external AI agents (opencode, Claude Desktop, Cursor, Continu

## 星数曲线

```mermaid
xychart-beta
    title "jyjeanne/ditacraft 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-29 19 → 2026-12-28 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c4c569601683` · [字段定义](../../DATASET.md)*
