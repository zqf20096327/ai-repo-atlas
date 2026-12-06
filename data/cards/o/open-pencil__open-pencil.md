# open-pencil/open-pencil

⭐ 10,338 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/open-pencil/open-pencil) · [官网](https://openpencil.dev) · 组织维护

**开源设计编辑器：打开 .fig 文件并内置 AI 生成设计**

开源（MIT）设计编辑器，可读写 .fig、.pen、.sketch 文件，以 Tauri v2 桌面应用（约 20 MB 安装包）、浏览器 PWA 及无头 CLI 三种形式提供。内置 AI 助手通过 100+ 工具创建和修改节点，采用 BYOK 方式接入模型服务；支持 WebRTC P2P 实时协作、XPath 查询、lint 分析、设计令牌提取、设计转代码导出，并提供 headless Vue SDK 供嵌入自定义编辑器。面向需要可编程访问设计文件的设计师与开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原生读写 .fig 文件，支持节点级复制粘贴与格式转换
- 内置 AI 聊天助手，100+ 工具创建/修改设计节点，BYOK 接入多家服务商
- 提供 headless CLI、XPath 查询、Figma Plugin API eval 与 MCP 服务器
- WebRTC P2P 实时协作（光标、跟随模式、语音通话），无服务器无账号

## 适用场景

- 在没有 Figma 账号的情况下打开和编辑 .fig 设计文件
- 通过聊天描述让 AI 生成或修改设计稿
- 用 CLI 脚本批量检查、导出、转换设计文件
- 与团队通过链接进行 P2P 实时协作设计

## 场景标签

 · 领域:设计工具

## 证据(README 行号)

> L9: Open-source design editor. Opens `.fig`, `.pen`, and `.sketch` design files, includes built-in AI, and ships as a pr
> L32: - **AI builds designs** — describe what you want in chat, 100+ tools create and modify nodes. Bring your own key fo

## 星数曲线

```mermaid
xychart-beta
    title "open-pencil/open-pencil 星数(近 26 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06"]
    y-axis "stars" 9130 --> 10447
    line [9239, 9706, 9755, 9788, 9808, 9831, 9849, 9863, 9889, 9912, 9938, 9962, 9979, 9998, 10024, 10065, 10114, 10135, 10156, 10169, 10189, 10221, 10268, 10293, 10320, 10338]
```

2026-11-06 9,239 → 2026-12-06 10,338（+1,099）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e9fcb7463d2c` · [字段定义](../../DATASET.md)*
