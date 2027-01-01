# hooosberg/AgentLimb

⭐ 112 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/hooosberg/AgentLimb) · [官网](https://agentlimb.com/) · 个人维护 · 中文 README

**让任意 MCP 客户端控制真实 Chrome 多标签页的本地桥**

由 Chrome 扩展与 100% 本地 MCP 桥（127.0.0.1）组成，任何支持 MCP 的 AI 客户端可借此控制用户真实登录的 Chrome：并发操作多个后台标签页与多 Profile，提供 17 个工具（网络捕获、控制台日志、JS eval、无障碍树读取、browser_batch 最多 20 步批量操作），并支持不经 OS 文件对话框的静默后台上传。安装走 Chrome Web Store 或离线 zip，本地 host 需 Node.js ≥18，MIT 许可，零云中转、零 npm 运行时依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Chrome 扩展 + 本地 MCP 桥，任何 MCP 客户端可接入（Windows/macOS/Linux）
- 复用真实登录态（cookies/会话/扩展），后台多标签与多 Profile 并发控制
- 原生静默文件上传 upload_file，无需弹出 OS 文件对话框
- 单次 browser_batch 最多 20 个动作，closed Shadow DOM 与 Lexical/ProseMirror 富文本支持

## 适用场景

- 让 AI agent 在我日常使用的 Chrome 里完成表单填写与内容发布
- 同时操作多个 Chrome Profile 做批量后台任务
- 用 Claude Code / Cursor 等 IDE agent 直接驱动浏览器

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L17: **AgentLimb is a cross-platform, MIT open-source Chrome extension + 100% local MCP bridge (`127.0.0.1`) that lets a
> L91: ┌─────────────┐  stdio MCP   ┌──────────────────────┐  SSE (push)  ┌─────────────────────┐

## 星数曲线

```mermaid
xychart-beta
    title "hooosberg/AgentLimb 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 94 --> 113
    line [95, 96, 97, 98, 99, 101, 102, 103, 104, 105, 107, 108, 109, 112, 112]
```

2026-12-02 95 → 2027-01-01 112（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `17197e029edc` · [字段定义](../../DATASET.md)*
