# suhan-dev/suhan-orchestration

⭐ 3 · Python · MIT · 推送 2026-11-24 · [GitHub](https://github.com/suhan-dev/suhan-orchestration) · 个人维护

**为 Claude Code 与 Codex 安装编排配置的终端管理器**

一个安装器/管理工具（命令 oche），为 Claude Code 和 OpenAI Codex（CLI 与 ChatGPT 桌面应用内 Codex）配置"主编排会话 + 三个固定子代理角色（executor/deep-reasoner/runner）+ 强制钩子 + 开关"。用户在终端 TUI 中为各子代理角色选择模型与推理强度，可用预设批量切换；PreToolUse 钩子阻止任意子代理类型、调用时覆盖模型、嵌套派生与多代理扇出。仅用 Python 3.8+ 标准库实现，仅在 macOS 上测试，文档为韩文。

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

- 三个固定子代理角色，模型与推理强度由用户在终端 TUI 中指定
- PreToolUse 钩子强制约束：阻止任意子代理、调用时模型覆盖、嵌套派生与扇出
- 模型别名（opus/sol 等系列名）自动跟随新版本，且不消耗 LLM token
- 支持 on/off 开关、预设（default/saver/max）与自定义预设保存

## 适用场景

- 为 Claude Code/Codex 的子代理指定低成本模型以控制用量
- 防止主会话派生时子代理继承顶层模型额度
- 在多个角色间一键切换模型强度预设组合

## 场景标签

 · 领域:开发者工具/LLM 编排

## 证据(README 行号)

> L3: > **English summary.** An installer that sets up an "orchestrator + three fixed sub-agents + enforcing hook + on/off
> L6: > whose model and reasoning effort *you* choose from the terminal (`oche`, with a keyboard TUI). A PreToolUse hook b
> L9: > Python 3.8+ standard library only; tested on macOS only; Linux uses the same POSIX paths but is untested, and Wind

## 星数曲线

```mermaid
xychart-beta
    title "suhan-dev/suhan-orchestration 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `184f8b06af1c` · [字段定义](../../DATASET.md)*
