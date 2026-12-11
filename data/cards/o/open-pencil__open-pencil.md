# open-pencil/open-pencil

⭐ 10,576 · TypeScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护

**开源设计编辑器：读取 .fig 文件并内置 AI 与可编程工具链**

基于 Vue 3 + Skia (WASM) + Tauri v2 的开源设计编辑器（MIT），可读写 .fig/.pen/.sketch 文件。内置 AI 聊天助手，通过 100+ 工具创建和修改画布节点，BYOK 方式接入多家模型端点，无自建后端；提供 MCP server 供 Claude Code、Cursor 等编码代理操控画布。附带 headless CLI（检查/查询/导出/lint/eval 脚本化操作）、Vue SDK 用于嵌入自定义编辑器，支持 WebRTC P2P 实时协作与可选 Cloud。桌面安装包约 20 MB，也可作为 PWA 在浏览器运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取并写入 .fig 原生文件，兼容 .pen 与 .sketch
- 内置 AI 助手 100+ 工具直接创建/修改设计节点（BYOK，无后端无账号）
- headless CLI + XPath 查询 + Figma Plugin API eval + MCP server，全操作可脚本化
- WebRTC P2P 实时协作（光标/跟随/语音），无需服务器与账号

## 适用场景

- 在本地或浏览器中打开和编辑 Figma/Sketch 设计文件
- 通过对话让 AI 生成和修改设计稿
- 把设计导出为 JSX/Tailwind 代码或设计 token
- 多人无服务器实时协作编辑同一文档

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3:  Open-source design editor. Opens <code>.fig</code>, <code>.pen</code>, and <code>.sketch</code> design files, inclu
> L42: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo
> L49: - **Vue SDK for custom editors** — headless components and composables for embedding OpenPencil into other apps or 

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 9732 --> 10652
    line [9808, 9831, 9849, 9863, 9889, 9912, 9938, 9962, 9979, 9998, 10024, 10065, 10114, 10135, 10156, 10169, 10189, 10221, 10268, 10293, 10320, 10338, 10355, 10452, 10576, 10576]
```

2026-11-12 9,808 → 2026-12-11 10,576（+768）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `74c96a3032ec` · [字段定义](../../DATASET.md)*
