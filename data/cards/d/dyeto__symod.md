# dyeto/symod

⭐ 6 · TypeScript · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/dyeto/symod) · 个人维护

**面向 LLM 应用与 agent 的自托管轻量链路追踪工具**

单二进制加一个 SQLite 文件的自托管服务，接收 OpenTelemetry（OTLP/HTTP）追踪数据，将每次 LLM 调用、工具调用与检索按时间线和 agent 步骤图展示，并给出耗时、费用与错误统计。支持 LangChain/LangGraph 经 Python SDK 接入，或任何 OpenTelemetry SDK 直接上报；提供 session 会话视图、评分（scores）写入与数据集实验对比功能，内置按模型 token 价格计算调用成本。默认无认证且仅监听 127.0.0.1，可通过环境变量开启登录与 API key；当前处于早期版本（v0.4），数据库与 API 结构可能变动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 接收 OTLP/HTTP 追踪，以时间线与 agent 步骤图展示 LLM/工具/检索调用
- 按 token 与内置价格表计算每次调用的美元成本，支持自定义价格文件
- Scores 与 Experiments：数据集逐项运行对比、评分聚合与趋势
- 单二进制+SQLite，Docker 镜像支持 linux/amd64 与 arm64

## 适用场景

- 本地或团队自托管查看 agent 应用的调用链路与开销
- 对比两次 prompt 或模型变更的实验运行结果
- 为 agent 会话记录逐轮问题、工具调用与回答

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: Symod ("see-mod", as in *see model*): lightweight, self-hosted tracing for LLM apps and agents. One binary, one SQLi
> L5: symod receives OpenTelemetry traces (OTLP/HTTP) and shows every LLM call, tool call and retrieval as a timeline buil

## 星数曲线

```mermaid
xychart-beta
    title "dyeto/symod 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-31 6 → 2027-01-01 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d585e1c35abf` · [字段定义](../../DATASET.md)*
