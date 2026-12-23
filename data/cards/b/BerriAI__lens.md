# BerriAI/lens

⭐ 114 · Rust · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/BerriAI/lens) · 组织维护

**AI agent 运行追踪与调查平台，可独立运行或嵌入 LiteLLM**

面向在自有基础设施上运行 agent 的团队：每次 agent 运行经 LiteLLM 网关生成一条 trace，Lens 记录输入、输出与工具调用，定位问题并将结果反馈给 agent。附带 Lens CLI，可在用户自有任务上按通过率与估算成本对比模型与 harness 配置；trace 数据存储在用户自己的 ClickHouse 中。通过 Git checkout 加 Docker Compose 本地部署，也可从 LiteLLM 侧边栏打开，支持 Helm 与分离部署。README 标注为 early access。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次 agent 运行生成一条 trace，包含输入、输出与工具调用
- Lens CLI 按通过率与估算成本对多个模型/harness 配置排名
- trace 存储在用户自己的 ClickHouse，支持独立或嵌入 LiteLLM 运行
- 提供 setup prompt，可由编码 agent 自动完成安装与验证

## 适用场景

- 排查 agent 运行中的失败原因并回传改进
- 在自有任务上对比不同模型与 harness 的通过率和成本
- 自托管环境下集中记录 LiteLLM 网关的调用轨迹

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L17: Agent swarms flow through the LiteLLM gateway into one trace per run, and Lens loops what it learns back into your 
> L26: **Evaluate models, harnesses, and custom agents on your own tasks**
> L44: **Run Lens on its own or open it inside LiteLLM.** Your traces stay in your own ClickHouse.

## 星数曲线

```mermaid
xychart-beta
    title "BerriAI/lens 星数(近 24 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 48 --> 120
    line [54, 67, 87, 88, 91, 90, 92, 93, 94, 96, 97, 100, 102, 104, 106, 107, 106, 107, 109, 110, 111, 113, 114, 114]
```

2026-11-24 54 → 2026-12-23 114（+60）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f1c4dbfafc7d` · [字段定义](../../DATASET.md)*
