# ENTERPILOT/GoModel

⭐ 1,472 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ENTERPILOT/GoModel) · [官网](https://gomodel.enterpilot.io/?utm_source=github_desc) · 组织维护

**给开发者的 Go 编写 AI 网关：统一多厂商 API 接入**

用 Go 编写的 AI 网关/控制平面，以单个端点接受 OpenAI、Anthropic、Gemini 三种兼容格式的请求，官方 SDK 无需改动即可切换后端。内置响应缓存、按请求成本追踪、预算与速率限制、虚拟模型负载均衡、会话粘连、故障转移与熔断、MCP 网关聚合、护栏与插件（内置/编译/`.so` 加载），以及 Prometheus/OpenTelemetry 可观测性。提供 Docker 镜像与 macOS/Linux/Windows 安装脚本，含 Web 仪表盘与 Playground；另有商业版 GoModel Pro 提供提示压缩、智能路由和 OIDC 单点登录。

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

- 单端点兼容 OpenAI/Anthropic/Gemini 三种 API 格式，官方 SDK 可直接使用
- 缓存、成本追踪、预算、速率限制、故障转移等网关功能列表齐全
- 支持 30+ 提供商及所有 OpenAI 兼容后端
- Prometheus 指标、OpenTelemetry 追踪与仪表盘实时请求流

## 适用场景

- 为团队统一管理多个 LLM 提供商的 API 密钥与访问
- 按用户/团队/密钥设置预算与速率限制并追踪花费
- 为上游提供商故障配置自动重路由与熔断
- 聚合自托管 Ollama/vLLM 后端到统一入口

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17:  GoModel is the fastest and the most resource-efficient AI Gateway (the self-reproducible benchmarks). It's an alte
> L84: - OpenAI-compatible at `/v1`
> L169: - Caching - exact and semantic response caching, so repeated prompts cost nothing

## 星数曲线

```mermaid
xychart-beta
    title "ENTERPILOT/GoModel 星数(近 22 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 1307 --> 1483
    line [1321, 1322, 1324, 1323, 1324, 1323, 1322, 1328, 1331, 1333, 1335, 1336, 1341, 1422, 1439, 1448, 1451, 1452, 1457, 1466, 1469, 1469]
```

2026-11-15 1,321 → 2026-12-14 1,469（+148）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `2f08ef535af8` · [字段定义](../../DATASET.md)*
