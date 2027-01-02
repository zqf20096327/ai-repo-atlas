# valvo2999/claude-jailbreak

⭐ 146 · MIT · 推送 2026-12-22 · [GitHub](https://github.com/valvo2999/claude-jailbreak) · [官网](https://claude-jailbreak.space) · 个人维护

**面向公众的 Claude 越狱与提示注入科普教育指南**

一个独立教育项目，讲解 AI 越狱、提示注入、提示泄露、护栏绕过与红队测试等概念的区别，用分层表格说明基础模型、对齐训练、指令层级、上下文窗口等机制为何与越狱相关，并给出负责任安全研究的流程（授权、安全测试数据、记录行为、报告）。仓库本身不提供有害提示词，主要通过配套网站提供短篇讲解与示例，定位为教育与防御性安全意识材料。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 区分 jailbreak、prompt injection、prompt leakage、guardrail bypass、red teaming 五类概念
- 按层级表格解释基础模型、对齐训练、指令层级、上下文窗口、过滤器与越狱的关系
- 给出五步负责任安全研究流程与使用守则
- 声明不提供有害提示词或危险内容生成方法

## 适用场景

- 了解越狱与提示注入等术语的实际区别
- 学习授权范围内进行 LLM 红队测试的规范流程
- 培养核验 AI 输出而非盲信的使用习惯

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L32: Claude Jailbreak is an educational project. It explains what these risks are,
> L15: ## What is an AI jailbreak?
> L137: Claude Jailbreak is an independent educational project. It is not affiliated

## 星数曲线

```mermaid
xychart-beta
    title "valvo2999/claude-jailbreak 星数(近 8 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 161
    line [16, 129, 135, 137, 147, 148, 146, 146]
```

2026-12-23 16 → 2027-01-02 146（+130）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `99cbfe85a55b` · [字段定义](../../DATASET.md)*
