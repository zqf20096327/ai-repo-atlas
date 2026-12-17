# trefeon/pi-freeflow

⭐ 164 · TypeScript · MIT · 推送 2026-12-16 · [GitHub](https://github.com/trefeon/pi-freeflow) · [官网](https://pi.dev/packages/pi-freeflow) · 个人维护

**为 Pi/OMP 编码代理提供免费模型清单与中继代理池的插件**

作为 Oh My Pi 与 Pi 宿主的扩展插件加载，提供 28 个经核验的免费模型清单（来自 OpenCode Zen、KiloCode Gateway、Cline、OVHcloud AI Endpoints）及动态发现的 Zen/Kilo 模型，上下文最长 1M。设计上保持精简：模型列表、中继代理与日志由本插件提供，思考与请求规范化由宿主处理。支持自建或 Cloudflare Workers/Deno Deploy/Vercel Edge 中继池分流请求、限流冷却与自动回退直连，并提供共享本地代理、模型别名与工具调用诊断日志。仅在 OMP 与 Pi 上运行。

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

- 28+ 免费模型清单随上游动态增删，上下文最长 1M
- 支持自建 WARP 池、Cloudflare Workers/Deno/Vercel Edge 中继分流请求
- 上游全部冷却时自动回退直连
- 工具调用诊断 JSONL 与可读日志

## 适用场景

- 零 API key 为 Pi/OMP 接入免费模型
- 共享 IP 遇限流时通过中继池分散出口
- 排查编码代理的工具调用失败原因

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Thin by design: a model list, a relay proxy, and a log. The host (`pi-ai`) handles thinking, normalization, and prov
> L18: |**Relay pool**|Route requests through your own relays: a self-hosted egress pool (many egress IPs on one small hos
> L52: > pi-freeflow is an extension loaded by the host, not a standalone CLI; it works

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/pi-freeflow 星数(近 15 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 135 --> 167
    line [137, 138, 139, 142, 144, 145, 147, 148, 149, 151, 152, 163, 165, 164, 164]
```

2026-11-18 137 → 2026-12-17 164（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `46e2faa3fb82` · [字段定义](../../DATASET.md)*
