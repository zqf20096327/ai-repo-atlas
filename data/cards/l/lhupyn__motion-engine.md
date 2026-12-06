# lhupyn/motion-engine

⭐ 40 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/lhupyn/motion-engine) · [官网](https://lhupyn.github.io/motion-engine/) · 个人维护

**为 TalkingHead 虚拟形象生成表情与肢体动作的决策引擎库**

JavaScript 库，为 TalkingHead 形象提供表情与动作驱动：句子经分段器切分后送入决策模型 Jev（多选题式分类），为每句选择表情、头部与手部动作，再经 director 规则（置信度阈值、冷却、打断处理）过滤后播放。FACS 表情基于 ARKit blendshape，说话时让位于唇形同步。默认经 OpenRouter 调用模型，也支持自定义分类器与浏览器端 WebGPU 运行（实验性）。需自备 TalkingHead（1.7）与 52 ARKit/15 Oculus viseme blendshape 的形象。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策模型按句分类表情/头部/手部动作并带置信度，不依赖 LLM 输出标记
- FACS Action Unit 表情配方 + 头部与手部双身体通道
- director 规则过滤：置信度阈值、冷却时间、打断与去重
- 提供 Gemini Live / OpenAI Realtime / 文本聊天集成示例

## 适用场景

- 为语音助手或数字人对话加表情和手势
- 接入 Gemini Live 或 OpenAI Realtime 的转写驱动形象动作
- 避免在 LLM 提示词中加入表情标记

## 场景标签

 · 领域:虚拟形象/对话式 AI 动画

## 证据(README 行号)

> L3: Expressive face and body for TalkingHead avatars, decided by a classifier that reads the transcript — not by tags in
> L10: - **Jev decides.** Each sentence goes to Jev, TypeSafe's decision model, which picks an expression, a head movement
> L20: motion-engine gives that job to a decision model that answers multiple-choice questions instead of writing text, so

## 星数曲线

```mermaid
xychart-beta
    title "lhupyn/motion-engine 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-15", "2026-11-21", "2026-12-06"]
    y-axis "stars" 35 --> 41
    line [36, 38, 39, 40, 40]
```

2026-11-06 36 → 2026-12-06 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `b1159535b220` · [字段定义](../../DATASET.md)*
