# alisaitteke/photoshop-mcp

⭐ 1,272 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/alisaitteke/photoshop-mcp) · [官网](https://photoshop-mcp.com) · 个人维护

**用自然语言经 AI 助手控制 Photoshop 的 MCP 服务器**

一个 MCP 服务器，提供 128 个工具（111 个原子工具 + 17 个一步式 recipe），让 Cursor、Claude、VS Code 等 MCP 客户端或内置聊天窗口通过自然语言驱动 Photoshop 执行去背景、人像修饰、批量水印、社交平台导出等操作。依赖 Photoshop 2012+ 与 Node.js 18+。可选的 Jev 路由（实验性、opt-in）将单一安全命令直连 Photoshop 而不调用 LLM；生成填充等功能需要 Adobe 账号。项目为社区维护，与 Adobe 无官方关联。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 128 个工具（111 原子 + 17 一步式 recipe），多步操作合并为单个可撤销步骤
- 内置浏览器聊天窗口，可用 AI 提供商 API key 或复用 Claude Code / Gemini CLI 账号
- Jev 意图路由（实验性）：26 个安全命令无需 LLM 调用即可执行
- 提供 Cursor 插件与 claude mcp add 安装方式

## 适用场景

- 通过对话批量去除人像背景并保留可编辑蒙版
- 为 Instagram/X 批量导出与尺寸适配设计稿
- 整个文件夹批量加水印且不动原图
- 把宽幅设计拆分为多页轮播图

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L22: **Chat with Photoshop like a colleague.** Describe what you want in plain words —
> L63: Under the hood: 128 tools (111 atomic + 17 one-step recipes) — full list in
> L122: ### Option 2 — Inside your AI app (Cursor, Claude, VS Code)

## 星数曲线

```mermaid
xychart-beta
    title "alisaitteke/photoshop-mcp 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 963 --> 1300
    line [991, 1001, 1012, 1017, 1024, 1029, 1035, 1048, 1065, 1071, 1077, 1081, 1090, 1110, 1116, 1136, 1144, 1165, 1178, 1182, 1190, 1203, 1217, 1229, 1236, 1247, 1272]
```

2026-12-01 991 → 2026-12-30 1,272（+281）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e94cc120a99` · [字段定义](../../DATASET.md)*
