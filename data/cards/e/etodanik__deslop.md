# etodanik/deslop

⭐ 72 · HTML · MIT · 推送 2026-12-23 · [GitHub](https://github.com/etodanik/deslop) · 个人维护

**用心理语言学规则去除 AI 文本痕迹的 Claude 技能**

一个安装到 Claude skills 目录的技能包：按语料库语言学与心理语言学研究规则修订草稿，去除模型生成文本的典型特征（tells）。规则在人工与模型回答相同提示词的三个公开语料上校验过。核心流程为扫描—定级删减（lossless/trim/short/core 四档）—改写—复检，改写前后各扫描一次以避免换用新的 tell，并用脚本核对事实未丢失。核心工具仅需 Python 3，可选深度分析需 spaCy/torch/transformers。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- lossless/trim/short/core 四档删减级别，可指定保留程度
- 改写前后各扫描一次并核对事实与长度不变式
- tell 列表由可再生的语料数据生成，随模型版本更新
- 核心扫描脚本仅依赖 Python 3，附 evals 回归用例

## 适用场景

- 把 Claude 写的客户邮件改得更像人写的
- 发布前对文档、PR、界面文案跑一遍去 AI 味修订
- 研究中复现或扩展人类与模型文本差异的检查规则

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: deslop is a Claude skill that revises a draft to remove the fingerprints of LLM-generated prose. Its rules come from
> L71: 2. Scan the draft. The scanner lists each problem with the sentence it's in, the reviser's own model-family tells, 

## 星数曲线

```mermaid
xychart-beta
    title "etodanik/deslop 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 57 --> 73
    line [58, 71, 72, 72]
```

2026-12-23 58 → 2027-01-02 72（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `99b983f2501d` · [字段定义](../../DATASET.md)*
