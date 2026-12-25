# makimoto-ai/kawa

⭐ 19 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/makimoto-ai/kawa) · [官网](https://www.makimoto.ai/) · 组织维护

**面向 APAC 团队的新加坡托管多语种语音转写 API**

Makimoto 出品的开源对话式 AI 转写基础设施，托管于新加坡，服务有 APAC 数据驻留与合规要求的团队。当前提供事后转写 API 与交互式 playground：提交录音、轮询任务，获得带说话人分离与分段时间戳的转写文本，并可继续摘要、打标或个人信息脱敏。五阶段可替换流水线（重采样、VAD/说话人分离、降噪、语音识别、后处理）。MIT 许可，含 Python SDK、Postman 集合与 Gradio 示例；实时 API 与自托管流水线在路线图中，尚未提供。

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

- 提供 /v1/transcriptions 等 REST API，带说话人分离与分段时间戳
- 转写后可调用 summarize/tag/redact，支持纯文本直入
- 官方 Python SDK（pip install makimoto-kawa），内置轮询、错误处理与配额检查
- 音频与转写文本存储在新加坡境内，面向 PDPA/MAS 合规场景

## 适用场景

- 转写录音通话、语音邮件并归档分析
- 对客户对话内容做摘要与打标
- 替换文本中的个人数据后留存记录
- 在新加坡数据驻留要求下处理客户音频

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L12: **Kawa is live.** Makimoto Kawa is the first open-source conversational AI infrastructure built and hosted in Singa
> L64: Submit a recording, poll the job, then read the transcript with speaker separation and segment-level timestamps. A 
> L90: 4. Speech-to-text inference

## 星数曲线

```mermaid
xychart-beta
    title "makimoto-ai/kawa 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-26 19 → 2026-12-25 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `6afcf46ea308` · [字段定义](../../DATASET.md)*
