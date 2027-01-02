# BrianV1981/locomo-v2

⭐ 10 · Python · NOASSERTION · 推送 2026-05-22 · [GitHub](https://github.com/BrianV1981/locomo-v2) · [官网](https://github.com/BrianV1981/aim-ecosystem) · 个人维护

**面向 LLM 记忆系统评测者的修正版长期对话记忆基准数据集**

对 LoCoMo（Maharana et al., ACL 2024）基准的社区修正版：合并 locomo-audit 的 156 处 ground-truth 修正，剔除依赖失效图片链接的 63 题，将 1,860 题划分为纯文本集与可验证图像集，并提供 base/web/llava/minicpm/local 五个 JSON 数据变体。评测改为端到端 LLM-as-a-Judge，删除 evidence 数组；配套 benchmark_toolkit 提供 geminicli/opencode 两套评测环境、Ghost Judge 脚本与 AGENTS.md 人格提示。评测框架自述为进行中的实验性方法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 修正 99 处 ground-truth 幻觉并剔除 63 道死链题，全部变体含相同 1,860 题
- 五个数据变体：纯文本、多模态 web、LLaVA/MiniCPM caption 内置、离线 local
- 姐妹仓库本地保存 787 张存活图片及多模型 OCR 转录 JSON 缓存
- benchmark_toolkit 提供 Ghost Judge 评测脚本与 AGENTS.md 评分人格

## 适用场景

- 评测自己的记忆 agent 在长对话问答上的表现
- 需要可复现、无死链的多模态 RAG 基准环境
- 测试检索系统的严格 top-k 限制下表现

## 场景标签

`模型评测` `RAG` · 领域:评测与运维

## 证据(README 行号)

> L6: **LoCoMo V2** is a community-corrected, 100% solvable version of the original LoCoMo (Long-term Conversational Memor
> L8: This repository fixes fatal structural flaws in the original dataset that previously prevented accurate end-to-end m
> L53: - **`/data/`**: The core datasets. Includes the `errors.json` audit file, the V1 original `locomo10.json`, and all 

## 星数曲线

```mermaid
xychart-beta
    title "BrianV1981/locomo-v2 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `29b843fe7893` · [字段定义](../../DATASET.md)*
