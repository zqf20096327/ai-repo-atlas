# tsquare-js/tsquare

⭐ 12 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/tsquare-js/tsquare) · [官网](https://tsquare.dev) · 个人维护

**供 LLM 撰写线框图的纯文本 DSL，渲染为 SVG/PNG**

一种描述低保真界面线框的纯文本语言与配套工具：文本经解析校验（错误带行号便于模型自我修正）后由 Satori 渲染为 SVG、resvg 转 PNG。提供 CLI（render/check/fmt/prompt/playground）、Node/浏览器库、React 组件、VS Code 扩展、Obsidian 插件及文档站点集成插件。README 提供面向模型的系统提示词、Claude skill 与托管 MCP server，使模型可生成并自检线框。需 Node 20 或更新版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本 DSL 按行解析，错误信息带行号，供模型修复自身输出
- tsquare prompt 输出面向模型的系统提示词，含 write→check→render 修复流程
- 提供远程 MCP server，接入 Claude、ChatGPT、Cursor、VS Code 等工具
- CLI 无需安装即可用 npx 运行，支持 SVG/PNG 输出与 stdin

## 适用场景

- 让 LLM 根据描述直接生成界面线框图并渲染为图片
- 在 Notion/GitHub/文档站中以图片链接或代码块嵌入线框
- 产品原型讨论时用纯文本描述多设备界面并预览

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L8: Wireframes in plain text: easy for LLMs to write, fast to render as SVG or PNG. A small text language for low-fideli
> L60: - **Any model:** the system prompt, or the hosted MCP server for Claude, ChatGPT, Cursor, VS Code and other tools t
> L135: tsquare prompt                     # system prompt for models

## 星数曲线

```mermaid
xychart-beta
    title "tsquare-js/tsquare 星数(近 5 点)"
    x-axis ["2026-11-02", "2026-12-09", "2026-12-13", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6 --> 13
    line [7, 10, 11, 12, 12]
```

2026-11-02 7 → 2026-12-24 12（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a03e7ecbfc01` · [字段定义](../../DATASET.md)*
