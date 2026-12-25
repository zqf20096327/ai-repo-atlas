# chusimin/zhiheng-agent-eval

⭐ 4 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/chusimin/zhiheng-agent-eval) · 个人维护 · 中文 README

**给 Agent 团队做评测门禁的本地平台：AI 拆需求出题判分**

从需求文档（PRD）出发的 Agent 评测平台：AI 拆解需求、生成评测集与判分标准，人工校准 LLM 裁判（人机一致率门槛 80%），再按放行/拦下/待复核输出上线门禁结论，并对失败案例做四步归因回流。提供评测记录对比、Bad Case 台账、评测集版本留档等页面；数据保留在本机，Node.js 22+ 本地运行，不填模型密钥可用纯规则模式跑演示。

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

- AI 拆需求→出题→写判分标准，人工校准裁判后自动跑评测
- 门禁机制输出放行/拦下/待复核的上线结论
- 七步闭环方法论：含归因四步与 Bad Case 台账
- 三种 Agent 接入方式：HTTP 接口、OpenAI 兼容接口、本地 Node.js 模块

## 适用场景

- Agent 新版本上线前跑评测集做门禁把关
- 把 Bad Case 归因结果回流成下一步改进清单
- 从飞书/Word 需求文档自动生成评测集与判分标准
- 在本地管理评测集版本并与基线对比

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L18: 大多数评测工具解决「怎么把题跑起来、怎么打分」。知衡补齐的是前后两头：**题从哪来、能不能上线、错了怎么改**。
> L79: - **需要**：Node.js 22+；一个 OpenAI 兼容接口的模型密钥（AI 拆解、出题、LLM 裁判、归因）；导入 Word 需要 Python 3（macOS、Linux 自带）。

## 星数曲线

```mermaid
xychart-beta
    title "chusimin/zhiheng-agent-eval 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `245320a09b4c` · [字段定义](../../DATASET.md)*
