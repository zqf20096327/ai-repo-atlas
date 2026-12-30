# ningkaikok/dotty-tutor

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/ningkaikok/dotty-tutor) · 个人维护 · 中文 README

**面向中文教材的 AI 出题与错题陪练平台**

以 AI 教学为场景的全栈参考架构：PDF/扫描教材经 MinerU OCR 结构化后生成互动试题，文本与视觉双模型审校，判题与掌握度由确定性代码（SymPy 三态判等、不可变作答证据）裁决，LLM 被约束在状态机护栏内。学生端提供七种题型、分层提示与错题陪练；教师端提供掌握看板与讲评清单。Docker Compose demo profile 零密钥可本地运行，定位为可内测的工程参考实现，多租户与公网商业化明确暂缓。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- LLM 受限于确定性状态机护栏，mastered 标记须过变式验证
- 掌握度由 (publication_id, question_id) 不可变作答证据实时派生
- PostgreSQL 实现租约队列、心跳续租与 SSE 进度推送，无中间件
- CI 门禁限制 Mock 仅用于模型/OCR/TTS 外部边界

## 适用场景

- 把纸质教材或试卷转成可作答的互动练习
- 学生针对错题做多轮陪练与变式复习
- 教师查看班级知识点掌握分布并复核 AI 判定

## 场景标签

`RAG` `OCR` · 领域:知识与检索

## 证据(README 行号)

> L13: 面向中文教材、试卷与个人错题复习，Dotty Tutor 探索的核心问题是：**当大语言模型天然存在幻觉与行为漂移时，如何用确定性程序、不可变证据链和单人可维护的工程纪律，构建一个严肃、可审计、可恢复的 AI 应用系统。**
> L60: - **内容生产与教材管理（`/studio`）**：体验可续传 PDF 上传、教材课件制作与不可变发布流程（接入 Ollama / DeepSeek / OpenAI 兼容接口后可用真实模型）。
> L77: |外部 Runtime|OpenAI 兼容接口 / DeepSeek / Ollama / Codex CLI / Mock；MinerU / pypdf；Azure Speech / Qwen3-TTS / Web Speech

## 星数曲线

```mermaid
xychart-beta
    title "ningkaikok/dotty-tutor 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-30"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-01 12 → 2026-12-30 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `39aac0d0706e` · [字段定义](../../DATASET.md)*
