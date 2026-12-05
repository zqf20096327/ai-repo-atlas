# leopiney/neuralnoise

⭐ 228 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/leopiney/neuralnoise) · 个人维护

**多智能体协作生成播客脚本与音频的 Python 工具**

NeuralNoise 是一个 Python 包，用 AG2 多智能体流水线生成播客：内容策展人经 Firecrawl 检索选题、分析器摘要与选段、项目经理规划章节、写手与编辑迭代脚本、赞助商代理插入广告口播、后期制作生成 show notes；脚本经 ElevenLabs 或 OpenAI 合成语音，并用 pydub/FFmpeg 做音频处理。支持从 URL/文件/主题输入，生成的分段 JSON 可手动编辑后增量重新生成。需要 Python 3.11、FFmpeg 及 OpenAI/ElevenLabs API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 类 AG2 智能体分工：策展、分析、规划、写作、编辑、广告、后期
- 支持 ElevenLabs 或 OpenAI 语音合成（后者为可选项之一）
- 编辑分段 JSON 后仅重新生成修改的音频段
- Content curator 可按主题自动检索并挑选至多三个来源

## 适用场景

- 把网页文章或 PDF 转成播客节目
- 给定主题自动检索资料并产出完整剧集
- 生成带赞助商口播和 show notes 的播客脚本

## 场景标签

`多智能体` `语音合成` `AI 写作` · 领域:Agent 开发

## 证据(README 行号)

> L14: NeuralNoise is an AI-powered podcast studio that uses multiple AI agents working together. These agents collaborate
> L18: - 🔍 Content analysis, script generation, and content edition using AG2 agents that hand the work off to each other
> L41: The main objective of NeuralNoise is to create a Python package that simplifies the process of generating AI podcas

## 星数曲线

```mermaid
xychart-beta
    title "leopiney/neuralnoise 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-05"]
    y-axis "stars" 227 --> 229
    line [228, 228]
```

2026-12-03 228 → 2026-12-05 228（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a4a868d6215e` · [字段定义](../../DATASET.md)*
