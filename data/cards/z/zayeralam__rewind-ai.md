# zayeralam/rewind-ai

⭐ 6 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/zayeralam/rewind-ai) · [官网](https://zayeralam.github.io/rewind-ai/) · 个人维护

**给 Python AI agent 提供确定性回放调试与低延迟护栏**

面向 Python AI agent 的调试与护栏运行时：通过 @trace/@tool/wrap_llm 装饰器记录 LLM 响应与工具结果，事件异步写入 SQLite WAL；失败步骤可本地回放并从指定步骤 fork，用 --override 注入修正后的响应继续执行，不重复调用 LLM API。CLI 提供 list/inspect/replay 命令，输出延迟与成本统计，回放启动记录写入 JSONL 审计日志。由 Rust 引擎加 Python SDK 构成，用 Maturin 构建混合包。README 说明延迟指标为回归测试上限，非硬件无关的服务保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 失败 agent 步骤本地回放与 fork，用 override 修正响应而不消耗 API 额度
- Rust 引擎 + SQLite WAL 异步写入，护栏评估与回放拦截有亚毫秒级回归测试上限
- CLI 覆盖 run 列表、步骤/哈希/载荷检查与带审计日志的 replay
- 内置模型费率与兜底 token 估算的成本记账

## 适用场景

- agent 在某一步因无效 JSON 失败后，本地修正该步响应并继续复现流程
- 查看 agent 运行的每步延迟、成本与响应哈希
- 为 agent 请求加低延迟护栏检查

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: Deterministic replay and low-latency guardrails for Python AI agents, backed by a Rust engine and SQLite WAL.
> L61:      |  @trace / @tool / wrap_llm
> L66: Events are appended asynchronously to a dedicated SQLite writer. Replay loads the selected run's LLM responses and 

## 星数曲线

```mermaid
xychart-beta
    title "zayeralam/rewind-ai 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-07", "2026-12-26", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-11-30 3 → 2026-12-29 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `18c2cec96351` · [字段定义](../../DATASET.md)*
