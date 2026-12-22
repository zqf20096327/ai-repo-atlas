# open-pencil/open-pencil

⭐ 10,960 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护

**开源设计编辑器：读写 .fig 文件并内置 AI 设计助手**

基于 Vue 3 + Skia WASM + Tauri v2 的开源设计编辑器，可读写 .fig、.pen、.sketch 文件，提供桌面安装包（约 20 MB）与浏览器 PWA 两种形态。内置 AI 助手（⌘ J）通过 100+ 工具创建与修改画布节点，采用 BYOK 方式接入各家模型端点，无需后端与账号；同时提供 MCP server 供 Claude Code、Cursor 等编码代理操作画布，以及 headless CLI、XPath 查询、Figma Plugin API 的 eval 执行、设计 token 提取、lint 与多格式导出，另附 headless Vue SDK 用于嵌入自建编辑器。协作方面支持 WebRTC P2P 房间与可选 Cloud 文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读写 .fig/.pen/.sketch 文件，支持节点级复制粘贴
- 内置 AI 助手：100+ 工具创建/修改节点，BYOK 多提供商接入，无后端无账号
- MCP server + CLI + eval + XPath，全流程可脚本化控制文档
- WebRTC P2P 实时协作（光标/跟随/语音通话），无需服务器与账号

## 适用场景

- 在开源工具中打开和编辑 Figma 设计文件
- 通过对话让 AI 生成或修改设计稿
- 用 CLI/脚本批量检查、导出、转换设计文件
- 团队通过分享链接进行实时协同设计

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L42: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo
> L3:  Open-source design editor. Opens <code>.fig</code>, <code>.pen</code>, and <code>.sketch</code> design files, inclu
> L145: Press ⌘ J ( Ctrl J on Windows and Linux) to open the AI assistant. It has 100+ tools that can create shapes, set f

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 26 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 9931 --> 11053
    line [10024, 10065, 10114, 10135, 10156, 10169, 10189, 10221, 10268, 10293, 10320, 10338, 10355, 10452, 10576, 10619, 10639, 10661, 10688, 10727, 10751, 10805, 10848, 10888, 10915, 10960]
```

2026-11-23 10,024 → 2026-12-22 10,960（+936）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3f30c7fbe730` · [字段定义](../../DATASET.md)*
