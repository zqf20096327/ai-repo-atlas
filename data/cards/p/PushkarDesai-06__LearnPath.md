# PushkarDesai-06/LearnPath

⭐ 13 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/PushkarDesai-06/LearnPath) · [官网](https://learnpathxyz.vercel.app) · 个人维护

**为学习者生成并动态调整个性化课程路径的 AI 学习平台**

学习者用自然语言描述目标后，系统通过澄清循环明确主题，生成 8 题诊断测验估算水平，编写按先修关系排序的课程，并用逐块引导的私人导师讲解。关键机制是 LLM 只负责出题、讲解、评分判词，掌握度（EWMA）与课程排序由确定性代码计算，同一事件序列产生相同路径。课程生成以异步任务+轮询方式运行，支持闪卡（SM-2 简化版、可导出 Anki）、30 次/天的多风格重讲与疑问问答线程。技术栈为 Next.js + MongoDB + OpenAI Agents SDK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 与确定性代码分层：掌握度与课程排序可复现、可单元测试
- 5 难度带诊断测验，取最高连续通过带估算水平，剔除猜测命中
- 课程生成与交互演示以排队任务运行，页面轮询获取
- 闪卡按简化 SM-2 调度，可导出为 Anki 可导入的制表符文件

## 适用场景

- 为自定学习目标生成带先修顺序的课程路径
- 跟着逐块引导的导师学课并提问解惑
- 用闪卡加间隔重复巩固课程内容

## 场景标签

 · 领域:教育/自适应学习

## 证据(README 行号)

> L3: **An adaptive learning platform that builds a curriculum around what you already know — and rebuilds it as you learn
> L20: |Authoring questions, lessons, explanations, tutoring|**LLM**|`lib/ai/agents/*`|
> L22: |Mastery, ordering, gating, what comes next|**Deterministic code**|`lib/domain/*`|

## 星数曲线

```mermaid
xychart-beta
    title "PushkarDesai-06/LearnPath 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-11"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-06 13 → 2026-12-11 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `36c12e7debad` · [字段定义](../../DATASET.md)*
