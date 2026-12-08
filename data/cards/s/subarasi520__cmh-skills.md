# subarasi520/cmh-skills

⭐ 3 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/subarasi520/cmh-skills) · 个人维护 · 中文 README

**语言学与社科研究者的语料-模型-人核验 agent 技能**

面向语言学与社会科学语料研究的 Agent Skills 技能与 Python 工具包：语言模型逐条读取语料实例，判定词义、考证首见年份、按 codebook 编码文档、标注立场或框架；语料提名候选、代码检索实例、模型逐条判定记入 append-only 账本，再以盲样人工标注测量各层错误率，按证据分层与消隐规则汇总结果。适用于 Claude Code、Codex、Cursor、Gemini CLI 等读取 SKILL.md 的 agent，脚本为纯 Python 3.11+ 标准库，也可脱离 agent 使用；README 明确列出不应使用的场景（无实例可证的统计、对个人的决策等）。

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

- 语料提名+代码检索+模型逐条判定+人工盲样校准的 CMH 核验流程
- 每条声明携带证据分层与实测错误率，无证据则不作声明
- 冻结协议（定义/提示词/规则哈希提交）防止事后调整
- 脚本为 Python 3.11+ 纯标准库，可独立于 agent 运行，附合成语料离线示例

## 适用场景

- 考证某个词义在历史报纸语料中最早出现的年份
- 对议会演讲或新闻语料按 codebook 做框架编码并按年/党派统计占比
- 由两名以上标注者盲样标注并计算逐类一致性
- 核查论文手稿中每个数字能否溯源到结果文件

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: An Agent Skills skill and a small Python toolkit for linguistics and
> L9: dating first attestations, coding documents with a codebook, classifying stance or frames. It
> L10: gives your agent a workflow, templates and scripts so that the results can be checked, and it

## 星数曲线

```mermaid
xychart-beta
    title "subarasi520/cmh-skills 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-08"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-08 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 mid · 依据 README sha `8f0c03b9f04e` · [字段定义](../../DATASET.md)*
