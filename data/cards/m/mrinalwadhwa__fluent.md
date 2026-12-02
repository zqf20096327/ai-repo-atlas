# mrinalwadhwa/fluent

⭐ 140 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/mrinalwadhwa/fluent) · [官网](https://fluent.computer) · 个人维护

**通过编码 agent 驱动的自主软件工厂，把想法转化为软件**

Fluent 以 skill 形式嵌入 Codex、Claude Code 等 coding agent，将团队愿景、bug 报告、用户反馈、生产日志与 agent 轨迹记录为 Observation，经对话塑形为 Work Item，由调度器分派给 Writer、Tester、Reviewer、Learner 等角色协作，评审结果回流 Writer，Expertise 沉淀指导后续工作。合并与部署需用户或 opt-in 策略授权。工作流含 Brief、EARS 格式 Behavior Specification、Technical Approach、Implementation Plan 四层上下文，每条行为附测试引用。安装目前仅支持 macOS，通过 npx skills CLI 装入项目本地 skill 目录，`fluent update` 带校验和验证升级。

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

- 通过 Codex/Claude Code/Pi 的 skill 接口以对话驱动命令行工厂
- Observation→Work Item→Writer/Tester/Reviewer/Learner 的多角色调度闭环
- Behavior Specification 采用 EARS 语法，每条行为附 Test 或 Untestable 引用
- 双队列机制分离人类决策与 agent 计算容量等待

## 适用场景

- 把 bug 报告、用户反馈、生产日志转化为待办软件工作项
- 通过对话塑形功能切片并生成可验证的行为规格
- 让 agent 在订阅与预算限额内自主排队执行工作
- 在 Discord 中远程审批与控制委托工作

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L3: Fluent is a factory that autonomously turns your team's vision, ideas, bug reports, user feedback, production logs, 
> L7: You use the factory through the Fluent skill in Codex, Claude Code, Pi, or another coding agent that supports skills

## 星数曲线

```mermaid
xychart-beta
    title "mrinalwadhwa/fluent 星数(近 14 点)"
    x-axis ["2026-10-30", "2026-10-31", "2026-11-01", "2026-11-06", "2026-11-08", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02"]
    y-axis "stars" 121 --> 141
    line [122, 123, 124, 122, 125, 130, 133, 135, 136, 137, 138, 139, 140, 140]
```

2026-10-30 122 → 2026-12-02 140（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `57e3493294c4` · [字段定义](../../DATASET.md)*
