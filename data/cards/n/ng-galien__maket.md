# ng-galien/maket

⭐ 21 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/ng-galien/maket) · [官网](https://ng-galien.github.io/maket/) · 个人维护

**给 AI 助手的视觉设计工作台：生成海报/传单等多页 HTML/CSS 文档**

一个以 MCP server 形式运行的设计工作台，让 Claude、Codex、Gemini 等 MCP 客户端在带实时预览的 HTML/CSS 画布上创作海报、传单、标签与社交帖子。提供品牌 charte 设计令牌、图片库、基于 JSON Schema 的数据驱动集合（每行渲染一页变体）、文档状态与修订历史、批注反馈、无头 Chromium 导出印刷级 PDF 以及 Gmail 草稿交付。提供 macOS/Windows/Linux 桌面安装包（App 自带运行时，无需 Node.js），也可经 npm 部署 Maket Server 用于无头/CI/纯浏览器场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP server 接入 Claude/Codex/Gemini 等客户端，AI 写入实时预览
- 数据驱动集合：JSON Schema 字段绑定 {{ 占位符 }}，每行渲染一个页面变体
- 文档状态模型：JSON Schema + 不可变修订历史，可经原生控件编辑并恢复
- PDF 导出（无头 Chromium）与 Gmail 草稿移交

## 适用场景

- 让 AI 助手帮我排版海报、传单和活动徽章
- 用一套模板批量生成产品标签或证书系列
- 维护带品牌规范的设计令牌并约束 AI 输出风格
- 把设计好的文档导出印刷级 PDF 或转成 Gmail 草稿

## 场景标签

 · 领域:设计/文档生成工具

## 证据(README 行号)

> L3: **Create visual documents with your AI assistant.** Maket gives Claude, Codex, Gemini, and other MCP clients an HTML
> L10: ng-galien/maket MCP server
> L23: Maket App is the default way to run Maket. It includes the interface, server,

## 星数曲线

```mermaid
xychart-beta
    title "ng-galien/maket 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-23 21 → 2026-12-22 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `5dc8a5929b12` · [字段定义](../../DATASET.md)*
