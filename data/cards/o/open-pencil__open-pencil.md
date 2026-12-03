# open-pencil/open-pencil

⭐ 10,268 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护 · 中文 README

**开源设计编辑器，可编辑 .fig 文件并内置 AI 设计助手**

基于 Tauri v2 / Vue 3 / Skia 的开源（MIT）设计编辑器，读取和写入原生 Figma 文件与 .pen 格式。核心功能包括组件与变体、auto layout/CSS Grid、实时协作（WebRTC P2P + Yjs）、设计转代码导出、lint 与 design token 提取。AI 机制：内置聊天助手通过 100+ 工具创建和修改画布节点，BYOK 接入多家模型供应商；另提供 MCP server 供外部 agent 连接运行中的应用。桌面安装包约 20 MB，也可作为网页 PWA 运行，官方构建每日发送一次匿名 ping。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取/写入原生 Figma（.fig）文件与 pen.dev 文档
- 内置 AI 助手以 100+ 工具创建/修改画布节点，BYOK 接入多家供应商
- MCP server 使 Claude Code、Cursor 等外部 agent 可检查和修改打开的文档
- WebRTC P2P 实时协作，无需服务器与账号

## 适用场景

- 打开和编辑 Figma 设计文件而不依赖 Figma 平台
- 通过对话让 AI 生成和修改设计节点
- 用 CLI 检查、导出、转换设计文件并做设计系统分析
- 与团队通过链接实时协作编辑文档

## 场景标签

 · 领域:设计/创意工具

## 证据(README 行号)

> L9: Open-source design editor. Opens `.fig` and `.pen` design files, includes built-in AI, and ships as a programmable t
> L34: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo
> L41: - **Vue SDK for custom editors** — headless components and composables for embedding OpenPencil into other apps or 

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03"]
    y-axis "stars" 9137 --> 10370
    line [9471, 9507, 9522, 9239, 9706, 9755, 9788, 9808, 9831, 9849, 9863, 9889, 9912, 9938, 9962, 9979, 9998, 10024, 10065, 10114, 10135, 10156, 10169, 10189, 10221, 10268]
```

2026-10-31 9,471 → 2026-12-03 10,268（+797）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `26efe648ddc1` · [字段定义](../../DATASET.md)*
