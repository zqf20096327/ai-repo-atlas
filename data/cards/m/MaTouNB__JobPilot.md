# MaTouNB/JobPilot

⭐ 37 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/MaTouNB/JobPilot) · 个人维护 · 中文 README

**给求职者的 BOSS 直聘自动化引擎，AI 只起草不乱发**

面向个人求职者的本地自动化引擎，围绕 BOSS 直聘做岗位扫描、消息起草与投递执行。将 LLM（读 JD、写 1–3 句定制自我介绍草稿）与浏览器执行层解耦：SQLite 双层状态机、队列去重、审批闸门、单写者锁与幂等 token 控制发送行为；内置随机节流、日上限与安全验证熔断停机。macOS 走 Safari 静默驱动，其他平台走 Chrome CDP，提供 CLI 与本地 SSE 网页监控台，通过 AGENTS.md/SKILL.md 与主流 AI Coding Agent 协作。仅限个人求职用途，README 声明不含绕过验证码等功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双层显式状态机（任务执行 + 岗位生命周期）与审计历史
- 个人真实能力事实库约束 LLM 起草，审批闸门人工拍板
- macOS Safari AppleScript 后台静默驱动 / Chrome CDP 回退
- 零第三方 Python 依赖，本地 SSE 单文件监控台

## 适用场景

- 扫描多个城市的岗位并自动去重入库
- 让 AI 对照我的履历起草打招呼语，批准后再发送
- 实时查看投递进度与转化漏斗，遇到风控自动停机交人处理

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **Agent-Native 本地求职工作流引擎与静默浏览器驱动（BOSS 直聘）**
> L18: 1. **想和做彻底分离**：LLM 只对照你的「个人真实能力事实库」读 JD、写 1–3 句定制自我介绍，**绝不编造经历**；浏览器执行层只负责拿锁、点击、发送并**回读气泡核验**。
> L109: 把 `JobPilot` 目录直接交给 **Claude Code / Codex / Cursor / Antigravity / Gemini CLI**：

## 星数曲线

```mermaid
xychart-beta
    title "MaTouNB/JobPilot 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-16", "2026-12-18"]
    y-axis "stars" 27 --> 38
    line [28, 36, 37, 37]
```

2026-12-04 28 → 2026-12-18 37（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `f612d337fbd5` · [字段定义](../../DATASET.md)*
