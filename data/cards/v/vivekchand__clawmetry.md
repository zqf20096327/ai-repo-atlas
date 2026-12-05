# vivekchand/clawmetry

⭐ 440 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/vivekchand/clawmetry) · [官网](https://clawmetry.com) · 组织维护 · 中文 README

**为 AI agent 提供监控与治理：会话、工具调用、token 与成本**

以 Python 包与桌面应用形式提供的 agent 可观测工具：读取本机 agent 运行时已写出的会话文件与日志，无需 SDK 或代码改动，在一个仪表板展示会话时间线、逐工具回放、token 与成本分解、上下文窗口利用率与异常信号。开源版可读取 4 个运行时，其余 28 个由闭源 clawmetry-pro 配套组件在付费计划下读取。控制类功能（审批、工具风险策略、审计日志）为付费 Pro 计划，观察为默认模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取本地会话文件与日志，无需 SDK、无代码改动
- 支持 32 个 agent 运行时的统一仪表板，按运行时区分上下文窗口度量
- 会话回放、逐工具追踪、token/成本分解与异常标记
- 上下文覆盖率 API 区分'运行干净'与'无法观测'

## 适用场景

- 在一台机器上同时监控多个编码 agent 的成本与行为
- 排查 agent 循环调用、重复失败等问题
- 为 agent 设置预算上限并通过 Slack/Telegram 等接收告警
- 对高风险工具调用执行事前审批

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: **Observability and governance for digital agents and physical AI.** Follow
> L54: |**What it does**|Reads the session files and logs your agents already write. No SDK, no code change, no instrument
> L65: ## Works with 32 agent runtimes

## 星数曲线

```mermaid
xychart-beta
    title "vivekchand/clawmetry 星数(近 11 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-15", "2026-11-22", "2026-11-25", "2026-11-26", "2026-12-05"]
    y-axis "stars" 434 --> 441
    line [436, 435, 436, 437, 436, 437, 439, 437, 439, 440, 440]
```

2026-11-02 436 → 2026-12-05 440（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `04655c849224` · [字段定义](../../DATASET.md)*
