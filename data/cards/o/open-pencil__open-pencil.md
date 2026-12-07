# open-pencil/open-pencil

⭐ 10,355 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护

**开源设计编辑器，读写 .fig 文件并内置 AI 助手**

基于 Tauri/Skia/Vue 的开源设计编辑器，可读写 .fig、.pen、.sketch 文件，支持组件与变体、自动布局、实时协作（WebRTC P2P + Yjs）、云端可选托管。内置 AI 助手带 100+ 工具创建和修改画布节点，BYOK 方式接入多家模型服务商；提供 headless CLI（XPath 查询、lint、格式转换、导出 PNG/JSX/PPTX 等）、Figma Plugin API 兼容的 eval 脚本、MCP server 供外部 agent 操作打开的文档，以及嵌入其他应用的 Vue SDK。桌面安装包约 20 MB，亦可作为 PWA 在浏览器运行。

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

- 读取与写入原生 Figma .fig 文件，兼容 Sketch/pen.dev 文档
- 内置 AI 助手 100+ 工具，BYOK 接入 OpenRouter/Anthropic/OpenAI/DeepSeek 等或兼容端点
- headless CLI：XPath 查询、lint、格式转换、多格式导出，支持 Figma Plugin API 的 eval 脚本
- MCP server 连接 Claude Code/Cursor/Windsurf 等 agent 操作打开的文档

## 适用场景

- 无需 Figma 账户查看、编辑和导出 .fig 设计文件
- 用自然语言对话让 AI 创建和修改设计节点
- 通过脚本/MCP 批量检查、转换、导出设计资产与 design tokens
- 团队通过 WebRTC 链接实时协作编辑设计稿

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L9: Open-source design editor. Opens `.fig`, `.pen`, and `.sketch` design files, includes built-in AI, and ships as a pr
> L34: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo
> L137: Press ⌘ J ( Ctrl J on Windows and Linux) to open the AI assistant. It has 100+ tools that can create shapes, set f

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 9128 --> 10466
    line [9239, 9706, 9755, 9788, 9808, 9831, 9849, 9863, 9889, 9912, 9938, 9962, 9979, 9998, 10024, 10065, 10114, 10135, 10156, 10169, 10189, 10221, 10268, 10293, 10320, 10338, 10355]
```

2026-11-07 9,239 → 2026-12-07 10,355（+1,116）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `eba17c372ed0` · [字段定义](../../DATASET.md)*
