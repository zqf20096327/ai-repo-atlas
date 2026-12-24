# trappka/hermes-time-context

⭐ 3 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/trappka/hermes-time-context) · 个人维护

**Hermes Agent 插件：每轮注入当前时间、会话时长与自定义时间窗口**

为 Hermes Agent 提供 per-turn 时间上下文的插件：通过 pre_llm_call 钩子把一行时钟读数（日期、星期、时间、UTC 偏移、会话时长、上一轮耗时）附加到当前用户消息末尾而非系统提示词，从而保持提示缓存字节稳定。支持用户自定义命名时间窗口（如办公时间、静音时段）并附带窗口内行为规则，提供 now 工具与 /time-context 聊天命令管理窗口，每轮约 30 tokens 开销，仅用标准库，无第三方依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每轮注入时间读数且不破坏提示缓存（写入用户消息尾部）
- 命名时间窗口+附带行为规则，支持跨午夜区间与英/俄日名
- now 工具与 /time-context 聊天命令按需查询和管理窗口
- 无第三方依赖，纯标准库实现

## 适用场景

- 让 agent 在回答部署时机等判断时知道当前真实时间
- 给 agent 配置办公/静音/维护时段及其行为规则
- 避免 agent 每次花费一次 tool call 执行 date 命令

## 场景标签

 · 领域:LLM 基础设施/Agent 工具

## 证据(README 行号)

> L30: Hermes has a purpose-built slot for per-turn text: `pre_llm_call` returns `{"context": ...}` and
> L47: hermes plugins install trappka/hermes-time-context --enable
> L54: Requires Hermes Agent `>=0.21.5`. No third-party dependencies — standard library only.

## 星数曲线

```mermaid
xychart-beta
    title "trappka/hermes-time-context 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `6195f5bdbe4b` · [字段定义](../../DATASET.md)*
