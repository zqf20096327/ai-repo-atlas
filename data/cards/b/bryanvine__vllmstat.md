# bryanvine/vllmstat

⭐ 20 · Python · Apache-2.0 · 推送 2026-11-25 · [GitHub](https://github.com/bryanvine/vllmstat) · 个人维护

**vLLM 服务性能的交互式终端监控仪表盘**

一个零基础设施的终端 TUI 工具，直接抓取 vLLM 服务器内置的 /metrics 端点并每秒刷新渲染，展示并发、吞吐、缓存与 KV 内存、延迟百分位、投机解码接受率及各 GPU 状态。支持单实例与多实例（fleet）监控、Docker 与本机进程自动发现、--once --json 快照输出用于脚本化，并可通过常驻 daemon 长期累计 GPU 能耗与电费成本。面向运维或开发 vLLM 推理服务的用户，替代 Prometheus+Grafana 的日常监控路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 直接抓取 vLLM /metrics 端点，一条命令无需额外基础设施
- 监控并发、吞吐、KV 缓存、TTFT/TPOT 延迟百分位与投机解码接受率
- 多实例 fleet 总览与单实例下钻，支持 Docker/进程自动发现
- 能耗与电费 daemon 长期统计，支持分时电价配置

## 适用场景

- 日常查看 vLLM 推理服务器是否繁忙、瓶颈在排队还是批次
- 排查延迟毛刺与 KV 缓存耗尽导致的抢占
- 监控本地多 GPU 容器与远程服务器组成的实例集群
- 脚本化采集 JSON 快照做告警

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **`nvtop` for vLLM** — a zero-infrastructure interactive terminal dashboard for vLLM serving performance.
> L11: `vllmstat` replaces that for day-to-day monitoring. One command, no infrastructure. It scrapes the vLLM server's bu

## 星数曲线

```mermaid
xychart-beta
    title "bryanvine/vllmstat 星数(近 3 点)"
    x-axis ["2026-11-21", "2026-12-09", "2026-12-20"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-21 19 → 2026-12-20 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2dc4f2bd21ca` · [字段定义](../../DATASET.md)*
