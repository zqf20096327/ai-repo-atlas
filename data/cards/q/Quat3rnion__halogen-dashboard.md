# Quat3rnion/halogen-dashboard

⭐ 42 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/Quat3rnion/halogen-dashboard) · 个人维护

**为 Halogen LLM 推理服务器提供实时监控面板**

由单个 Rust 进程（Collector）每秒读取 Halogen 推理服务器的 /metrics，历史数据存入 SQLite，并向网页推送实时数据。面板展示状态、生成速度、吞吐、Prefill 速度、Busy Slots、队列请求、KV 池使用率、Prompt 缓存命中率、Draft 接受率等指标，支持 Live 到 30 天的时间范围、深浅主题与自定义布局。限制：Collector 必须是唯一读取 Halogen /metrics 的客户端，Prometheus 只能读取 Collector 的 /metrics。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust Collector 每秒采集指标，SQLite 存储历史数据，网页实时展示
- 指标覆盖生成/吞吐/Prefill/队列/KV 池/Prompt 缓存/Draft 接受率
- 支持 Live 5 分钟至 30 天时间范围，图表可拖拽调整布局
- 内置 fake-halogen 模拟器可无真实服务器试用，并支持注入故障事件

## 适用场景

- 运行 Halogen 推理服务器时实时监控状态与吞吐
- 排查推理服务的队列积压与 KV 池饱和问题
- 查看 24 小时/7 天/30 天的历史运行曲线与宕机记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: A live dashboard for the Halogen LLM inference server. One Rust process (the Collector) reads Halogen each second, k
> L30: ## Important: one reader only

## 星数曲线

```mermaid
xychart-beta
    title "Quat3rnion/halogen-dashboard 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 30 --> 44
    line [31, 32, 34, 35, 36, 37, 38, 39, 40, 41, 42, 43, 42, 42]
```

2026-11-20 31 → 2026-12-19 42（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `2b0d0df72691` · [字段定义](../../DATASET.md)*
