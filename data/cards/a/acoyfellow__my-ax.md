# acoyfellow/my-ax

⭐ 43 · TypeScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/acoyfellow/my-ax) · 个人维护

**自托管在 Cloudflare 上的单人个人 AI Agent 运行环境**

部署在用户自己的 Cloudflare 账户内、由 Cloudflare Access 登录保护的单操作者个人 Agent。它可跨多个执行面行动：持久沙箱容器（快照到 R2）、通过出站 companion 连接的本地机器、Cloudflare Browser Rendering 渲染的公开网页，以及沙箱化的 Svelte UI 产物/PWA。核心机制包括可终止的工具调用（SIGKILL 进程组）、每个动作生成可查收据、定时任务与可复用程序、最多 1,000 个并行只读子任务、全双工语音模式，以及人工审批卡（ask_user）。依赖 Cloudflare Workers/Containers/D1/KV/R2/Workers AI/Browser Rendering 等服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨沙箱容器、已连接机器、无头浏览器与沙箱 UI 产物四个执行面运行
- 每个动作生成可查看的收据，Stop/abort 真正终止沙箱进程组与工具调用
- 单次调用最多派生 1,000 个只读子任务，自适应窗口与退避
- 全双工语音模式与 Web Push 注意事项推送

## 适用场景

- 部署一个仅自己可访问的个人 Agent 处理日常任务
- 让 Agent 在本地机器上执行命令并随时取消
- 为常用流程设置定时任务和可复用脚本
- 让 Agent 同时处理多项只读子任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: **A single-operator personal agent on Cloudflare.** You deploy it in your own Cloudflare account behind your own Clo
> L24: - **Async owner loop.** You do not babysit turns — you return to **Check-in** (`GET /api/check-in` or MCP `my_ax_ch

## 星数曲线

```mermaid
xychart-beta
    title "acoyfellow/my-ax 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 43]
```

2026-11-22 40 → 2026-12-21 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `902272a64b38` · [字段定义](../../DATASET.md)*
