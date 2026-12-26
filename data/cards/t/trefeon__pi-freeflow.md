# trefeon/pi-freeflow

⭐ 168 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/trefeon/pi-freeflow) · [官网](https://pi.dev/packages/pi-freeflow) · 个人维护

**为 Pi/Oh My Pi 提供免费模型清单与中继代理池的插件**

作为 Pi 与 Oh My Pi（OMP）宿主的扩展插件运行，本身不含模型推理：提供 28 个经核验的免费模型清单（另动态发现 Zen 与 Kilo 兼容模型，上下文最长 1M）、本地共享代理守护进程（127.0.0.1:28180）、中继池路由与自动回退、模型别名与 :effort 思考深度后缀、日志与工具调用诊断文件。模型上游退役时按 410/401 等判定自动从清单剔除。需宿主加载，非独立 CLI，仅支持 OMP 与 Pi。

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

- 28+ 免费模型清单，来源含 OpenCode Zen、KiloCode Gateway、Cline、OVHcloud AI Endpoints
- 自维护目录：上游退役模型按死亡判定自动剔除，重现时自动复活
- 中继池支持自托管 WARP、Cloudflare Workers、Deno Deploy、Vercel Edge 四种部署方式
- 本地共享代理守护进程，token 门控且仅监听回环地址

## 适用场景

- 在 Pi/OMP 中以 $0 成本使用多来源免费模型
- 共享 IP 触发限流时通过自建中继池分散出口
- 排查编码 agent 的工具调用失败原因

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Thin by design: a model list, a relay proxy, and a log. The host (`pi-ai`) handles thinking, normalization, and prov
> L52: > pi-freeflow is an extension loaded by the host, not a standalone CLI; it works

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/pi-freeflow 星数(近 16 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26"]
    y-axis "stars" 142 --> 171
    line [144, 145, 147, 148, 149, 151, 152, 163, 165, 164, 165, 166, 168, 169, 168, 168]
```

2026-11-27 144 → 2026-12-26 168（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `fdccd7e04316` · [字段定义](../../DATASET.md)*
