# yang2020chen/pi-extension-convergence

⭐ 19 · TypeScript · MIT · 推送 2026-12-08 · [GitHub](https://github.com/yang2020chen/pi-extension-convergence) · 个人维护 · 中文 README

**为 Pi Coding Agent 提供收敛引导的扩展，减少模型过度复测**

以 TypeScript 单文件（convergence.ts）形式分发的 Pi Coding Agent 扩展，通过 Pi 官方 Extension API（tool_call/tool_result/steer 消息）针对深度推理模型反复重跑同一测试、耗尽步数超时的问题进行干预：监测工具调用，在单测通过且核心 API 验证通过或同一测试无代码变更连续通过 3 次时向模型下一轮发送引导消息，并过滤 /health、只读命令等假证据；模型再次修改源码时清空证据并重新解锁引导。附带配套 system prompt 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 两级引导：强证据（test PASS + runtime API PASS）触发强引导，同测试 3 次 PASS 触发软引导
- 严格证据过滤：/health、sqlite3 查询、ls/read/grep 不计入完成证据
- 源码再次修改即清空证据池并解锁 steering 的自愈机制
- 通过 Pi 官方 Extension API 干预，不使用 SIGKILL 或命令拦截

## 适用场景

- 为使用深度推理模型的 Pi 会话减少重复验证循环与步数超时
- 在全局层面为所有 Pi 工作区启用收敛保护
- 长时间编码 agent 任务中控制步骤消耗

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L7: > **Production-grade Convergence & Anti-Overthinking Steering Extension for Pi Coding Agent.**
> L25: Unlike naive supervisors that violently kill processes (`SIGKILL`) or blindly intercept bash commands, `pi-extensio
> L81: Pi automatically discovers extensions in `.pi/extensions/` on startup.

## 星数曲线

```mermaid
xychart-beta
    title "yang2020chen/pi-extension-convergence 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-25 19 → 2026-12-24 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `46f0e70ba1a0` · [字段定义](../../DATASET.md)*
