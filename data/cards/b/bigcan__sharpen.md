# bigcan/sharpen

⭐ 12 · Python · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/bigcan/sharpen) · 个人维护

**AI agent 驱动的量化策略构建工具：从想法到可部署系统**

Sharpen 是一个量化策略构建工具，设计为由 Claude Code、Codex 等 AI 编码 agent 驱动，仓库内置 agent 遵循的规则文件（CLAUDE.md），规定预注册规范、验证门槛与 RL 训练流程。用户以自然语言提出想法，agent 编写信号、配置与测试并运行管线，经过七层验证漏斗、回测与证伪工具、Crucible 自动 alpha 挖掘、深度强化学习训练（SAC/IQN/BDQ/PPO 等），最终可部署到模拟或实盘（六个券商适配器）。README 声明所有性能数字来自历史模拟或模拟账户，非投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 CLAUDE.md agent 规则：预注册规范、确定性验证门槛、分阶段训练协议
- 七层信号验证漏斗与证伪工具集（walk-forward、timing null、deflated Sharpe、PBO 等）
- Crucible 自动 alpha 挖掘：LLM 提出假设且结构上无法读取分数以避免自拟合
- 深度 RL 训练栈与分布式 Optuna GPU 超参搜索，六个券商适配器执行

## 适用场景

- 用自然语言描述想法并让 agent 完成信号构建、验证与证伪
- 自动化挖掘 alpha 因子并进行多重检验校正
- 训练强化学习交易策略并分阶段走完训练管线
- 部署到模拟账户并配置监控、漂移检测与 kill switch

## 场景标签

`金融量化` `强化学习` · 领域:学习与行业

## 证据(README 行号)

> L5: Sharpen is an agentic-AI, full-featured quant strategy builder — from a concept to a validated, trained and deployme
> L11: Sharpen is built to be driven by an AI coding agent such as Claude Code or Codex. The rules the

## 星数曲线

```mermaid
xychart-beta
    title "bigcan/sharpen 星数(近 6 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 13
    line [6, 8, 10, 11, 12, 12]
```

2026-10-18 6 → 2027-01-02 12（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `aadbc693e062` · [字段定义](../../DATASET.md)*
