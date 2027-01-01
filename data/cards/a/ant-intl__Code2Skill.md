# ant-intl/Code2Skill

⭐ 469 · Python · 推送 2026-12-25 · [GitHub](https://github.com/ant-intl/Code2Skill) · [官网](https://ant-intl.github.io/Code2Skill/) · 组织维护

**从源码合成可验证 agent 过程性技能的流水线与技能库**

面向发表对齐的实现仓库：从 19,769 个 GitHub 仓库解析函数与方法等源码单元，抽取结构化技能记录，经源码盲重生成与等价性判定保留通过验证的记录，输出含溯源与检索元数据的 JSONL 及目的索引。供 agent 研究者构建可检索的技能库（CodeSkillBank，约 100 万条记录）。运行时零第三方 Python 依赖，通过标准库调用 OpenAI 兼容端点；无许可证声明，处于预发布状态，判据为 LLM 一致性检查而非程序等价性证明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 源码盲重生成+等价判定验证技能可执行性
- 19,769 仓库合成 1,006,822 条记录 / 750,748 张目的卡
- 零第三方依赖，标准库调用 OpenAI 兼容端点
- 离线确定性示例客户端覆盖全部流水线阶段

## 适用场景

- 为 agent 构建可检索的过程性技能库
- 在 SWE-bench 类基准上增强 code agent 能力
- 复现论文中的技能合成流水线实验

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L13: Trajectory-based skill acquisition requires costly online rollouts inside target environments before an agent can l
> L21: This repository is a publication-oriented implementation aligned with
> L52: OpenAI-compatible `/chat/completions` endpoint through the standard library.

## 星数曲线

```mermaid
xychart-beta
    title "ant-intl/Code2Skill 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 425 --> 473
    line [429, 431, 469, 469]
```

2026-12-26 429 → 2027-01-01 469（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4f68d6d943c1` · [字段定义](../../DATASET.md)*
