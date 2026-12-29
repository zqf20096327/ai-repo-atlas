# wentbackward/hikyaku

⭐ 14 · Go · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wentbackward/hikyaku) · [官网](https://hikyaku.ai/) · 个人维护

**AI 推理代理与负载均衡器：统一管理多后端模型路由**

用 Golang 编写的推理工作负载路由层：客户端指向单一 URL，代理将请求透明转发到 vLLM、云端 API 等任意 OpenAI 兼容后端，不做协议翻译。提供虚拟模型（同一底层模型多套参数画像）、KV-cache 亲和的负载均衡与故障迁移、三层采样参数合并（defaults/caller/clamp）、OpenTelemetry 指标与 Prometheus 导出、请求全文按需捕获。SSE 流直通，配置热重载。单静态二进制，约 7 MB Docker 镜像，面向部署推理后端的开发与运维人员。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 虚拟模型：同一底层模型按不同参数画像命名，客户端切换模型名即切换行为
- 四种负载均衡策略（sticky_least_loaded/least_loaded/round_robin/single）与故障迁移
- defaults < caller < clamp 三层采样参数合并与锁定
- OpenTelemetry 指标（TTFT、token 数、生成速度）+ Prometheus 导出与请求日志

## 适用场景

- 多个推理后端（本地 vLLM + 云端 API）统一入口供团队客户端接入
- 为不同任务暴露同名模型的不同温度/thinking 配置
- 通过 OpenTelemetry 指标监控推理延迟与吞吐
- 调试上游请求体排查提示缓存与上下文长度问题

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: An enterprise grade, highly performant route virtualizer for your infrerence workloads. Written in Golang for speed
> L112: The proxy **does not translate between protocols**. A client speaking OpenAI chat completions (`/v1/chat/completio

## 星数曲线

```mermaid
xychart-beta
    title "wentbackward/hikyaku 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-11-30 12 → 2026-12-29 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5521e202d3ec` · [字段定义](../../DATASET.md)*
