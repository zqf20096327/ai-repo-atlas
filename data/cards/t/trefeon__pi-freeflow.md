# trefeon/pi-freeflow

⭐ 147 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/trefeon/pi-freeflow) · [官网](https://pi.dev/packages/pi-freeflow) · 个人维护

**为 Pi/OMP 编码代理提供免费模型清单与中继代理**

作为 Pi 与 Oh My Pi 宿主的插件运行，提供 30 个经核验的免费模型（含动态发现的 Kilo 模型，上下文最高 1M）。本体仅包含三部分：模型清单、中继代理池、工具调用诊断日志；思考与请求规范化由宿主处理。支持通过自托管 WARP 池、Cloudflare Workers、Deno Deploy、Vercel Edge 部署中继以分散请求 IP，带冷却与自动回退机制，模型清单随上游上下架自动增删。仅支持 OMP 与 Pi 两个宿主，不能独立运行。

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

- 30+ 免费模型清单随上游自动增删（410/401/模型级 404 触发退役）
- 中继池支持自托管 WARP、Cloudflare Workers、Deno Deploy、Vercel Edge 四种部署
- 本机 127.0.0.1:28180 共享代理，带 token 门控与日志轮转
- 工具调用诊断输出参数大小、有效性、失败分类

## 适用场景

- 在 Pi/OMP 编码代理中免费使用多家上游模型
- 共享 IP 触发限流后通过多中继分散请求
- 排查代理下模型工具调用的失败原因

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Thin by design: a model list, a relay proxy, and a log. The host (`pi-ai`) handles thinking, normalization, and prov
> L50: > pi-freeflow is an extension loaded by the host, not a standalone CLI; it works
> L18: |**Relay pool**|Route requests through your own relays: a self-hosted egress pool (many egress IPs on one small hos

## 星数曲线

```mermaid
xychart-beta
    title "trefeon/pi-freeflow 星数(近 19 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 95 --> 151
    line [106, 107, 110, 115, 99, 124, 127, 128, 132, 133, 134, 137, 138, 139, 142, 144, 145, 147, 147]
```

2026-10-29 106 → 2026-12-01 147（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `b162e65de90e` · [字段定义](../../DATASET.md)*
