# wsauret/flywheel

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/wsauret/flywheel) · [官网](https://flywl.sh) · 个人维护

**多端同步的编码 agent 团队，复用已有模型订阅**

开源编码 agent：给定目标与约束后，由多个 agent 在代码库上并行运行小规模实验，用结果决定下一步实现。核心机制包括：接入用户已有的付费订阅（Claude、ChatGPT、Copilot 等），按额度重置时间优先消耗快过期的账号；会话可在终端、浏览器、手机、VS Code 间同步；崩溃或额度耗尽后自动恢复；通过转录搜索而非长上下文回顾历史决策；按角色分配模型；支持远程机器部署与 CI/headless 运行。发布版内置 Claude 引擎，无需单独安装 Bun/Node。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 并行实验对比方案后再实现变更
- 按订阅额度重置时间自动在多个账号间切换，支持余额查询与花费告警
- 终端/浏览器/手机/VS Code 同一实时会话，托管 relay 端到端加密
- 检查点保存目标与决策，靠转录搜索回溯数周前的细节

## 适用场景

- 让 agent 团队并行试验多个实现方案后择优落地
- 多个模型订阅账号间自动调度，先用完内置额度
- 关掉终端后任务在服务器上继续跑，手机上跟进提问

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: Give Flywheel a goal and a few constraints. Its team of agents keeps planning brief. Agents run small experiments in
> L7: Flywheel is an open-source coding agent that puts the subscriptions you already have to work together. Follow the sa
> L57: Connect paid accounts for **Claude, ChatGPT, GitHub Copilot, SuperGrok, OpenCode Go, or OMP Pass**. Flywheel tries 

## 星数曲线

```mermaid
xychart-beta
    title "wsauret/flywheel 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-09", "2026-12-25"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-26 19 → 2026-12-25 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `aedb5701b019` · [字段定义](../../DATASET.md)*
