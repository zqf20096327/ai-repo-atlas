# MaTouNB/JobPilot

⭐ 37 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MaTouNB/JobPilot) · 个人维护 · 中文 README

**面向求职者的本地 Agent 驱动 BOSS 直聘投递工作流引擎**

将求职流程拆为「大脑（LLM 读 JD 与写定制草稿）」「骨架（SQLite 双层状态机、队列、去重、审批闸门）」「手（macOS Safari AppleScript 静默驱动 / Chrome CDP）」三层，供个人求职者在 AI Coding Agent（Claude Code/Codex/Cursor 等）协作下完成扫岗、首联、回复与跟进。内置随机节流、熔断停机、SSE 本地监控台，要求用户填写真实履历事实库以防编造；纯 Python 标准库零依赖，需 Python 3.10+，仅覆盖 BOSS 直聘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层显式状态机：任务执行状态 + 岗位生命周期，代码级校验合法流转
- macOS Safari 后台静默驱动（零第三方 Python 依赖）与 Chrome CDP 跨平台回退
- 单写者锁 + UUID token 幂等 + 类人节流与安全验证熔断停机
- 内置 AGENTS.md/SKILL.md 供主流 AI Coding Agent 开箱协作

## 适用场景

- 让 AI Agent 对照真实履历起草定制自我介绍与回复
- 分城分词批量扫岗并自动去重入队
- 通过本地网页监控台审批草稿、查看转化漏斗

## 场景标签

`浏览器自动化` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **Agent-Native 本地求职工作流引擎与静默浏览器驱动（BOSS 直聘）**
> L5: > 把「**大脑（LLM 读 JD & 写定制草稿）**」「**骨架（SQLite 状态机 / 队列 / 去重 / 审批闸门）**」「**手（macOS Safari 后台静默驱动 / Chrome CDP）**」彻底解耦，让 Cl
> L23: 3. **单写者锁 + 幂等 + 双层显式状态机**：

## 星数曲线

```mermaid
xychart-beta
    title "MaTouNB/JobPilot 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-23"]
    y-axis "stars" 27 --> 38
    line [28, 36, 37, 37]
```

2026-12-04 28 → 2026-12-23 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `987200ae2a92` · [字段定义](../../DATASET.md)*
