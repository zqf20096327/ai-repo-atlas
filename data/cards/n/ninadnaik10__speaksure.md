# ninadnaik10/speaksure

⭐ 23 · TypeScript · 推送 2026-12-07 · [GitHub](https://github.com/ninadnaik10/speaksure) · [官网](https://speaksure.ninadnaik.me) · 个人维护

**给招聘者的 AI 行为面试系统：实时分析语音自信度并生成反馈**

前后端分离的行为面试平台：React 前端录制候选人回答，FastAPI 后端将音频切分为 10 秒块，用 ONNX Runtime 运行 Wav2Vec2 特征提取与自训练 MLP 模型，逐块输出 1-5 分自信度预测；经 AssemblyAI 转写后计算语速等指标，再由 Gemini 生成反馈，结果存入 MongoDB 并在仪表盘可视化。部署需 AssemblyAI 与 Gemini 的 API Key 及 MongoDB 实例；生产模式拒绝默认 SECRET_KEY 与通配 CORS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Wav2Vec2 + 自训练 MLP 逐 10 秒块预测自信度（1-5 分）
- AssemblyAI 转写与语速/时长等语音指标计算
- Gemini 按答案相关性、自信度、语速、连贯性生成反馈
- pydantic-settings 校验配置，生产模式拒绝默认 SECRET_KEY

## 适用场景

- 面试过程中实时评估候选人的口头表达
- 面试后查看自信度、语速图表与 AI 反馈
- 招聘团队沉淀面试结果到数据库供复查

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L11: SpeakSure is an AI-powered behavioral interview system designed to assist hiring managers in shortlisting candidate
> L56: 1. **Audio Feature Extraction**: Wav2Vec2 transformer model (`facebook/wav2vec2-base-960h`)
> L58: 3. **Transcription**: AssemblyAI API

## 星数曲线

```mermaid
xychart-beta
    title "ninadnaik10/speaksure 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-12-09 23 → 2026-12-12 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `351aae343f2d` · [字段定义](../../DATASET.md)*
