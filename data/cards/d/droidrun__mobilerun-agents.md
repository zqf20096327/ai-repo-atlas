# droidrun/mobilerun-agents

⭐ 492 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/droidrun/mobilerun-agents) · 组织维护

**Mobilerun 的本地 agent 运行时：把自然语言目标转成手机操作**

为 Mobilerun 设备提供的本地 agent 运行时，提供三类算子：AgentOperator（快速选择器）、PlanningOperator（规划器+执行器）与 MacroAgentOperator（宏回放与交接）。通过 CLI 配置 provider、模型 profile 与 setup，在 Android/iOS 真机或云手机上执行任务，默认 25 步预算、进度守卫与屏幕定格延迟；运行产生 run.json/steps.jsonl 等记录，支持屏幕脱敏、宏修复与 pyproject 入口点插件扩展。面向需要在其设备上运行与对比 agent 的开发者，需自备模型 provider API key，调用可能产生费用。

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

- 三类算子：快速选择器、规划/执行器、宏回放与 agent 交接
- pyproject 入口点机制接入自定义 operator 与 memory block
- 默认进度守卫（重复调用/同屏停留/同屏回访上限）与可配置步数预算
- 屏幕/录制数据支持密码与保管库值的脱敏，遥测可用 DO_NOT_TRACK=1 关闭

## 适用场景

- 在 Android/iOS 手机上用自然语言驱动设置、应用等 GUI 操作
- 在同一设备环境上运行并对比不同 agent 的表现
- 录制操作宏并在受屏幕守卫保护下回放，必要时用模型辅助修复
- 通过插件注册自己的 operator 实现接入运行时

## 场景标签

`GUI 自动化` `模型评测` · 领域:效率与自动化

## 证据(README 行号)

> L3: Run model-guided tasks and guarded macro replay on Mobilerun devices.
> L18: This version pairs with `mobilerun==1.0.0`, `mobilerun-core==2.0.0`, and `mobilerun-sdk==6.4.0`. Pass a core `Async

## 星数曲线

```mermaid
xychart-beta
    title "droidrun/mobilerun-agents 星数(近 8 点)"
    x-axis ["2026-12-13", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-28"]
    y-axis "stars" 484 --> 493
    line [485, 486, 490, 491, 492, 491, 492, 492]
```

2026-12-13 485 → 2026-12-28 492（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `de6592e5332d` · [字段定义](../../DATASET.md)*
