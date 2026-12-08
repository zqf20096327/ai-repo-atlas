# airbnb/artificial-adversary

⭐ 402 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/airbnb/artificial-adversary) · 组织维护

**为文本分类模型生成对抗样本并做黑盒攻击测试的工具**

面向文本分类场景的对抗文本生成与评测库：通过字符替换、同义词替换、插入标点、大小写变换等 11 种文本级与词级变换生成对抗样本文本，再将模型视为黑盒、以预测函数接口模拟攻击并输出单次与分组攻击的性能指标 DataFrame。适用于训练数据增强与攻击下的性能下界评估。以 pip 安装的 Python 库形式提供，依赖 textblob 语料，README 注明项目处于活跃开发中。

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

- 11 种文本级/词级对抗变换（good_word_attack、synonym、swap_letters 等）
- 黑盒攻击模拟：仅依赖 predict_function，不依赖模型内部知识
- generate 与 attack 两步接口，输出指标 DataFrame 并可选 pickle 保存
- 支持随机种子与采样率控制，生成结果可配置

## 适用场景

- 在垃圾信息/欺诈文本检测模型上线前离线模拟混淆攻击
- 用生成的对抗样本做训练集增强以提升分类器鲁棒性
- 评估现有模型在各类型攻击下的性能预期

## 场景标签

`模型评测` `网络安全` · 领域:评测与运维

## 证据(README 行号)

> L13: This library allows you to generate texts using these methods, and simulate these kind of attacks on your machine l
> L35: **1) For data-set augmentation:** In order to prepare for these attacks in the wild, an obvious method is to train 

## 星数曲线

```mermaid
xychart-beta
    title "airbnb/artificial-adversary 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 401 --> 403
    line [402, 402]
```

2026-12-04 402 → 2026-12-08 402（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `8a40cf483080` · [字段定义](../../DATASET.md)*
