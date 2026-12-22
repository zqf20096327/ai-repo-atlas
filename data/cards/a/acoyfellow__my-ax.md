# acoyfellow/my-ax

⭐ 43 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/acoyfellow/my-ax) · 个人维护

**自托管在 Cloudflare 的个人 AI Agent 运行环境**

作者自用的单租户个人 AI 环境，部署于 Cloudflare（Workers、D1、KV、R2、Durable Objects、Containers、Access）。Agent 可在持久沙箱容器执行命令、通过出站伴侣程序操控个人机器、用 Browser Rendering 访问公网页面、生成沙箱化 Svelte 制品与 PWA。支持多模型路由、WebRTC 全双工语音、最多 1000 个子任务的并行委托、MCP 客户端与服务端接入、定时任务与人工审批。README 明确声明非面向他人的成品，无引导向导与兼容性承诺。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Agent 在持久 Linux 容器与出站配对机器上执行命令并快照到 R2
- 跨 Anthropic/OpenAI/Google/Workers AI 目录的模型路由与 WebRTC 语音模式
- 每次运行产生可检查的 receipt，停止按钮以 SIGKILL 终止容器进程组
- 通过 Streamable HTTP MCP 对外暴露自身，支持 MCP 客户端接入

## 适用场景

- 在 Cloudflare 上自托管一个可操作个人机器的 AI Agent
- 让 Agent 在沙箱中写文件、跑命令并留审计记录
- 通过语音对话并委托 Agent 执行后台任务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > My AX is a one-person personal AI operating environment on Cloudflare — built around my own machines, habits, tast
> L21: - **Voice-first or async — never babysitting a spinner.** Talk full-duplex over WebRTC (`GPT Live 1.2`, `GPT Realti
> L49: |**Cloudflare Agents SDK**|Durable identity, WebSockets, alarms/schedules, MCP connections, RPC, child runs|

## 星数曲线

```mermaid
xychart-beta
    title "acoyfellow/my-ax 星数(近 7 点)"
    x-axis ["2026-11-23", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-22"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 43, 43]
```

2026-11-23 40 → 2026-12-22 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `2e30fad62079` · [字段定义](../../DATASET.md)*
