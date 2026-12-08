# open-pencil/open-pencil

⭐ 10,452 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护

**开源设计编辑器：读写 Figma/Sketch 文件并内置 AI 与 MCP**

基于 Tauri v2 + Vue 3 + Skia WASM 的开源（MIT）设计编辑器，可读写 .fig/.pen/.sketch 文件，提供桌面安装包、浏览器 PWA 与 headless Vue SDK。AI 部分：内置聊天助手带 100+ 工具创建和修改画布节点，BYOK 接入多家模型服务，无后端无账号；提供 MCP server（stdio/HTTP）供 Claude Code、Cursor 等编码代理操控运行中的应用；CLI 支持 XPath 查询、格式转换、lint 分析、设计 token 提取与 Figma Plugin API 脚本执行。协作通过 WebRTC P2P 实现无服务器实时共同编辑。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI 聊天助手，100+ 工具创建与修改画布节点，BYOK 接入 OpenRouter/Anthropic/OpenAI/DeepSeek 等
- MCP server 连接编码代理检查、修改、导出打开的文档，CLI 可脱离应用直接处理文件
- 原生读写 .fig 文件，支持 XPath 查询、lint、格式转换与 JSX/Tailwind 导出
- WebRTC P2P 实时协作，无服务器无账号，含语音通话与跟随模式

## 适用场景

- 用自然语言描述让 AI 在画布上生成和修改设计
- 打开和编辑 Figma/Sketch 文件并导出为 PNG/SVG/PPTX/JSX 等
- 让 Claude Code/Cursor 等编码代理通过 MCP 检查和修改设计文档
- 团队通过分享链接进行无服务器的实时协同设计

## 场景标签

 · 领域:设计/生产力工具

## 证据(README 行号)

> L3:  Open-source design editor. Opens <code>.fig</code>, <code>.pen</code>, and <code>.sketch</code> design files, inclu
> L42: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo
> L43: - **Fully programmable** — headless CLI, XPath queries, Figma Plugin API plus an `openpencil` API via `eval`, MCP s

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 9642 --> 10419
    line [9706, 9755, 9788, 9808, 9831, 9849, 9863, 9889, 9912, 9938, 9962, 9979, 9998, 10024, 10065, 10114, 10135, 10156, 10169, 10189, 10221, 10268, 10293, 10320, 10338, 10355, 10355]
```

2026-11-08 9,706 → 2026-12-08 10,355（+649）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `7db0f96fc8af` · [字段定义](../../DATASET.md)*
