# alisaitteke/photoshop-mcp

⭐ 1,284 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alisaitteke/photoshop-mcp) · [官网](https://photoshop-mcp.com) · 个人维护

**用自然语言通过 AI 助手控制 Photoshop 编辑图像**

一个非官方社区维护的 MCP 服务器，将 Adobe Photoshop 接入 Cursor、Claude、VS Code 等 AI 客户端，提供 143 个工具（126 个原子操作 + 17 个一步式 recipe），覆盖去背景、人像修饰、批量水印、网页导出、轮播图拆分、RAW 校色等操作；每个多步 recipe 落地为 Photoshop 中的单个可撤销步骤。可选内置聊天窗口通过 npx 在浏览器打开，支持 API key 或复用 Claude Code/Gemini CLI 账号。需要 Photoshop 2012+ 与 Node.js 18+。实验性的 Jev 路由（opt-in）可将单条安全命令不经 LLM 直接执行。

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

- 143 个工具（126 原子 + 17 recipe）经 MCP 接入 Photoshop
- 多步 recipe 在 Photoshop 中为单个撤销步骤
- 内置浏览器聊天窗口，可用 API key 或 Claude Code/Gemini CLI 账号
- Jev 意图路由：单条安全命令跳过 LLM 直接执行（实验性、opt-in）

## 适用场景

- 批量去除产品图背景并导出透明 PNG
- 一句话生成适配 Instagram/X 的多尺寸导出与轮播图
- 人像修饰与 RAW 照片的光线、白平衡批量校正
- 在 Cursor/Claude 中用自然语言驱动 Photoshop 做图层操作

## 场景标签

`AI 助手` `图像视频处理` · 领域:对话与助手

## 证据(README 行号)

> L22: **Chat with Photoshop like a colleague.** Describe what you want in plain words —
> L24: does the clicking for you. Works with Cursor, Claude, or the built-in chat
> L32:  Jev routes each prompt before any LLM runs: one safe command goes straight to Photoshop with no LLM call; plans, v
> L148: claude mcp add photoshop -- npx -y @alisaitteke/photoshop-mcp

## 星数曲线

```mermaid
xychart-beta
    title "alisaitteke/photoshop-mcp 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 973 --> 1312
    line [1001, 1012, 1017, 1024, 1029, 1035, 1048, 1065, 1071, 1077, 1081, 1090, 1110, 1116, 1136, 1144, 1165, 1178, 1182, 1190, 1203, 1217, 1229, 1236, 1247, 1272, 1284]
```

2026-12-02 1,001 → 2026-12-31 1,284（+283）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `206de8e9568f` · [字段定义](../../DATASET.md)*
