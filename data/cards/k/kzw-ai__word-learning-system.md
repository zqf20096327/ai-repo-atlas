# kzw-ai/word-learning-system

⭐ 25 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/kzw-ai/word-learning-system) · [官网](https://learnchinese.kzwbelieve.top) · 个人维护 · 中文 README

**面向中级 CFL 学习者的自适应中文词汇学习平台**

基于北京大学硕士论文构建的全栈词汇学习系统：Next.js 前端 + Flask 后端，提供字→词→搭配→句子的多模块学习链。核心机制包括 VKS 词汇测试定位学习起点、改进 SM-2 间隔重复调度、多层推荐策略（紧急复习/计划复习/新内容）与毫秒级学习行为追踪。词表与材料来自论文阶段的 BCC 语料频率分析、依存句法搭配抽取等 NLP 处理；应用本身运行规则化自适应引擎，ML 模型不在代码库内。提供在线演示站点，亦可本地开发部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 改进 SM-2 算法的个性化间隔重复复习调度
- 多层推荐策略：紧急复习/计划复习/新内容匹配 + 置信度评分
- BCC 语料词频分级与搭配抽取支撑的课程内容
- PWA 支持离线使用与跨设备进度同步

## 适用场景

- 中级汉语学习者按个人水平安排每日词汇学习与复习
- 对外汉语教学实验中收集细粒度学习行为数据
- 通过 VKS 测试确定词汇学习切入点

## 场景标签

 · 领域:教育/语言学习

## 证据(README 行号)

> L13: An intelligent, adaptive vocabulary learning system for intermediate-level Chinese as a Foreign Language (CFL) lear
> L70: |**Research (thesis, not in this codebase)**|ML models (AdaBoost with Multinomial NB, Gaussian NB, XGBoost, voting 

## 星数曲线

```mermaid
xychart-beta
    title "kzw-ai/word-learning-system 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-11-29", "2026-12-23"]
    y-axis "stars" 24 --> 27
    line [26, 25, 25]
```

2026-11-24 26 → 2026-12-23 25（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `170f03798524` · [字段定义](../../DATASET.md)*
