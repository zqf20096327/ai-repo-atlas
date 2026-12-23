# trefeon/pi-freeflow

⭐ 169 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/trefeon/pi-freeflow) · [官网](https://pi.dev/packages/pi-freeflow) · 个人维护

**给 Pi/OMP 编码 agent 接入 29+ 免费模型的插件**

以 GitHub release tarball 分发的主机插件，仅运行于 Pi 与 Oh My Pi 两类编码 agent 宿主：提供一份免费模型清单（OpenCode Zen、KiloCode Gateway、Cline、OVHcloud AI Endpoints 来源，上下文最长 4M）、本地共享代理（127.0.0.1:28180）与工具调用诊断日志。模型清单随上游动态发现与退役（依据 410/401/404/400 判定）。支持自建中继池（WARP、Cloudflare Workers、Deno Deploy、Vercel Edge）分散出口 IP 以缓解限流，全部中继冷却时回退直连。无独立 CLI，非独立运行。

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

- 29+ 免费模型动态发现与自动退役/复活的自维护清单
- 中继池分散出口 IP，含冷却与自动回退直连机制
- 本地共享代理 loopback-only 且 token 门控，多会话复用
- 工具调用诊断 JSONL 与轮转日志

## 适用场景

- 让 Pi/OMP 免管理 API key 直接调用免费模型
- 出口 IP 被限流时通过中继池分散请求
- 排查 agent 工具调用失败原因

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Thin by design: a model list, a relay proxy, and a log. The host (`pi-ai`) handles thinking, normalization, and prov
> L52: > pi-freeflow is an extension loaded by the host, not a standalone CLI; it works

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/pi-freeflow 星数(近 16 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 140 --> 171
    line [142, 144, 145, 147, 148, 149, 151, 152, 163, 165, 164, 165, 166, 168, 169, 169]
```

2026-11-24 142 → 2026-12-23 169（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `353a45e7aeed` · [字段定义](../../DATASET.md)*
