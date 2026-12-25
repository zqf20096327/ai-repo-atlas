# zlxxlz1026/CSHI

⭐ 15 · Python · 推送 2026-12-22 · [GitHub](https://github.com/zlxxlz1026/CSHI) · [官网](https://doi.org/10.1145/3696410.3714858) · 组织维护 · 中文 README

**面向对话推荐系统研究者的 LLM 用户模拟器框架**

CSHI（Controllable, Scalable, Human-Involved）用 LLM 扮演与推荐系统对话的用户，用于评测对话推荐系统。通过插件控制用户可表达哪些偏好、如何回应推荐、以及随对话揭示自身兴趣；插件管理器按优先级顺序执行处理器并更新共享消息。论文还描述了人工编辑档案或加入对话的方式。仓库含 Streamlit 会话设置界面、离线快照示例与研究代码；原始交互 demo 在全新 checkout 中需要额外配置与代码修改，依赖版本未固定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 插件化用户模拟：user_profile_init、偏好初始化、意图识别、拒绝时揭示潜在偏好等阶段可配置
- 提供含 Toy Story 快照的离线检查路径，无需 API key 与第三方包
- 支持 ReDial、OpenDialKG 电影子集、MovieLens 三类数据来源的评测设置
- 附 WWW 2025 论文引用信息与泄漏排除后的 SR@10 对比数据

## 适用场景

- 评测对话推荐系统时模拟用户避免目标泄漏
- 研究用户模拟器插件机制并添加新行为
- 离线检查会话快照理解偏好初始化流程

## 场景标签

`模型评测` `推荐系统` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L10: **CSHI** (Controllable, Scalable, Human-Involved) uses an LLM to play the user in a conversation with a recommender
> L58: Stage configuration sets the execution order. Plugin settings control model names, attributes and triggers. You can
> L64: The study evaluates recommenders in two settings. **ReDial** and the movie subset of **OpenDialKG** supply annotate

## 星数曲线

```mermaid
xychart-beta
    title "zlxxlz1026/CSHI 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-23 15 → 2026-12-25 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `24c04c0a3d24` · [字段定义](../../DATASET.md)*
