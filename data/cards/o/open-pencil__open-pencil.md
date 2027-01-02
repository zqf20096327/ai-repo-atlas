# open-pencil/open-pencil

⭐ 11,921 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护

**开源设计编辑器：读写 Figma 文件、内置 AI 与无头 SDK**

OpenPencil 是一个开源（MIT）设计编辑器，可读写 .fig/.pen/.sketch 文件，提供桌面应用（Tauri v2，约 20 MB 安装包）、浏览器 PWA 与 npm CLI。AI 部分包括内置聊天助手（100+ 工具创建/修改节点，BYOK 多 provider）、桌面 coding agent 集成与 MCP server。可编程能力覆盖无头 CLI、XPath 查询、Figma Plugin API eval、设计 token 提取、lint 与多格式导出（PNG/SVG/PDF/PPTX/Tailwind JSX 等）；协作走 WebRTC P2P，无服务器无账号，另可选 Cloud 文档。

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

- 内置 AI 助手以 100+ 工具创建和修改设计节点，支持 BYOK 多 provider
- 无头 CLI：XPath 查询、lint、格式转换、设计 token 提取与多格式导出
- MCP server 可被 Claude Code/Cursor 等客户端连接操作打开的文档
- WebRTC P2P 实时协作（光标、跟随模式、语音通话），无需服务器与账号

## 适用场景

- 打开和编辑 Figma/Sketch 设计文件并本地导出
- 通过对话让 AI 生成或批量修改设计元素
- 在 CI 脚本中用 CLI 检查、lint、导出设计文件
- 团队无服务器实时协作编辑设计稿

## 场景标签

 · 领域:设计工具/桌面与 Web 应用

## 证据(README 行号)

> L3:  Open-source design editor. Opens <code>.fig</code>, <code>.pen</code>, and <code>.sketch</code> design files, inclu
> L42: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo
> L49: - **Vue SDK for custom editors** — headless components and composables for embedding OpenPencil into other apps or 

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10134 --> 12044
    line [10293, 10320, 10338, 10355, 10452, 10576, 10619, 10639, 10661, 10688, 10727, 10751, 10805, 10848, 10888, 10915, 10960, 10999, 11032, 11062, 11090, 11109, 11409, 11761, 11832, 11885, 11885]
```

2026-12-04 10,293 → 2027-01-02 11,885（+1,592）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `32f70a51276b` · [字段定义](../../DATASET.md)*
