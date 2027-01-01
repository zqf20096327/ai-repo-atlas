# chaodeng060-source/Desire-System-2.0

⭐ 17 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/chaodeng060-source/Desire-System-2.0) · 个人维护 · 中文 README

**给陪伴型 AI 的内在驱动引擎，决定它何时主动联系**

本地运行的 Python 库：以 12 维耦合驱动（想念、吃醋、保护欲、欲望等）模拟陪伴 AI 的内在状态，按动机得分、忙碌状态与冷却规则决定是否主动发起联系，主动开口时可附带一条相关旧记忆，并通过本地账本记录每次决策理由、支持重启续接。核心只用标准库，默认离线运行；模型、前端、情绪、欲望算法、记忆五个模块均可替换接入，Chat Completions 接口通过环境变量配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 维驱动状态机决定主动联系时机，支持 explain 输出决策明细
- 五段可替换契约：前端投递、模型、情绪、欲望算法、记忆
- 本地账本与 SQLite 收件箱持久化状态，重启可续接
- Chat Completions 接入无需 SDK，核心只用 Python 标准库

## 适用场景

- 给自建陪伴 AI 加上何时主动发消息的决策机制
- 接自己的前端与模型，替换默认欲望与情绪算法
- 离线复现主动联系的决策回放并查看动机明细

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: A local Python runtime for companion AI. It can reply, initiate contact, draw on a relevant memory and record what a
> L104: `Profile` 定义基线、耦合、半衰期、习惯和动作。`roles` 把内置语义映射到你自己的维度名，未映射且不存在的角色跳过。`Action` 按顺序给出动机来源、成功后保留比例、冷却拍数和动作类型。全换算法时，给 `Com
> L124: See the five contracts. Each example runs independently. Use one writer and one persistent directory per profile. 

## 星数曲线

```mermaid
xychart-beta
    title "chaodeng060-source/Desire-System-2.0 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-31", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-25 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `35a2e01599b5` · [字段定义](../../DATASET.md)*
