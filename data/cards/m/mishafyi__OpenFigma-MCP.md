# mishafyi/OpenFigma-MCP

⭐ 4 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/mishafyi/OpenFigma-MCP) · 个人维护

**让 Claude Code/Cursor 等 MCP 客户端读写 Figma 文件的服务器与插件**

由 MCP server 与 Figma 桌面插件组成的工具链：AI agent 通过 66 个工具读取文档、页面、组件、样式、变量、文本、原型连线，并创建/编辑图层、填充、自动布局、批量改文本、导出 PNG/JPG/SVG/PDF。每个文件一个会话、各自监听 3155–3164 端口，无需 WebSocket 中继；server 端附带设计系统 kit 指南目录。该仓库是 Talk to Figma MCP 的 fork，插件需在 Figma 桌面应用中手动导入运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 66 个 MCP 工具覆盖读取、创建、样式、组件、导出等操作
- 每个文件独立会话直连插件端口，无需中继
- 内置设计系统 kit 指南（如 iOS/iPadOS 27 → SwiftUI）
- 修复超时问题：隐藏窗口下 47 页组件列举 214 ms 完成

## 适用场景

- 让 agent 读取 Figma 设计稿后协助编码
- 通过自然语言批量替换文本、切换组件变体
- 把原型连线画出并导出页面图像

## 场景标签

 · 领域:开发者工具/设计协作

## 证据(README 行号)

> L24: An MCP server and a Figma plugin that let AI agents read and edit Figma and FigJam files: pages, layers and what
> L66: ### 🔌 No relay, a session per file

## 星数曲线

```mermaid
xychart-beta
    title "mishafyi/OpenFigma-MCP 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `bf4b62f47792` · [字段定义](../../DATASET.md)*
