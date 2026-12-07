# andrearaponi/walden

⭐ 65 · Go · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/andrearaponi/walden) · [官网](https://andrearaponi.github.io/walden/) · 个人维护

**规格驱动开发 CLI：证明代码符合规格并追踪失效证据**

开源 Go CLI，将功能从意图推进到认证发布：规格以 EARS 验收标准书写并附稳定 ID，每个叶子任务携带可执行验证证明，完成任务记录绑定规格链与代码的持久证据；文档或代码变更后以陈旧性标记暴露失效证明，`walden release check` 作为 CI 发布门。四阶段（需求→设计→任务→执行）各有审批门，人工审批不可代行。主要经编码 agent 驱动：AI skill 负责澄清、起草、规划，CLI 强制确定性部分。纯 Go 标准库，零外部依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- EARS 验收标准与 100% 覆盖的可追溯性矩阵（walden trace）
- 持久执行证据绑定规格与代码身份，变更后暴露陈旧证明
- AI skill（Skills CLI 安装）与 CLI 分工：起草与强制相分离
- 纯 Go 标准库，零外部依赖，安装脚本校验 SHA-256

## 适用场景

- 让编码 agent 按规格驱动流程完成功能并留发布证据
- CI 中用 release check 拦截证明失效的发布
- 既有仓库接入：adopt 评估已有规格并重放已完成证明
- 长期仓库用 consolidate 保持规格组合的一致性

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L31: Most teams run Walden through a coding agent. The AI skill handles the non-deterministic half — asking clarifying q
> L8: Walden proves that your code meets its spec, and shows what is no longer proven when either one changes. It is an op

## 星数曲线

```mermaid
xychart-beta
    title "andrearaponi/walden 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-27", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41 --> 67
    line [43, 58, 59, 60, 61, 62, 63, 65, 65]
```

2026-11-07 43 → 2026-12-07 65（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8e83261a80da` · [字段定义](../../DATASET.md)*
