# acoyfellow/my-ax

⭐ 43 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/acoyfellow/my-ax) · 个人维护

**自托管在 Cloudflare 上的个人 AI 代理运行环境**

面向单一操作者的个人 AI 代理环境，部署在 Cloudflare Workers/Durable Objects 上，以 Cloudflare Access 单一身份为信任边界，个人机器零入站端口。代理可通过 Spores 零容器单元、永久 Personal Apps（PWA）、持久 Linux 沙箱（快照至 R2）、外联配对机器（machinectl）、浏览器与 Canvas 等表面执行动作；支持 WebRTC 全双工语音与 24/7 自主任务，每次运行留有可查的 receipt，可用 brain_query 检索 90 天的速度、成本、工具与错误数据。README 明确声明这是作者自用环境，不承诺多租户或向后兼容。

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

- 以 Cloudflare Access 为唯一信任边界，个人机器零入站端口
- 多表面执行：Spores、Personal Apps、持久沙箱、配对机器、浏览器、Canvas
- WebRTC 全双工语音（OpenAI Realtime/Gemini Live/Workers AI）与 24/7 自主任务循环
- 每次运行生成 receipt，brain_query 可查 90 天运行 traces

## 适用场景

- 在自有 Cloudflare 账户上运行一个个人 AI 代理并远程操作配对机器
- 让代理长期自主执行任务并在完成时推送通知
- 为代理生成的 UI 与应用保持统一设计语言

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: > My AX is a one-person personal AI operating environment on Cloudflare — built around my own machines, habits, tast
> L21: - **Voice-first or async — never babysitting a spinner.** Talk full-duplex over WebRTC (`GPT Live 1.2`, `GPT Realti

## 星数曲线

```mermaid
xychart-beta
    title "acoyfellow/my-ax 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-21", "2026-12-24"]
    y-axis "stars" 39 --> 45
    line [40, 41, 42, 43, 44, 43, 43]
```

2026-11-25 40 → 2026-12-24 43（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a3d412b30495` · [字段定义](../../DATASET.md)*
