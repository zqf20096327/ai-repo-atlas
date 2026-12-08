# madebyzan/knovum

⭐ 120 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/madebyzan/knovum) · [官网](https://madebyzan.github.io/knovum/) · 个人维护 · 中文 README

**本地优先桌面 AI 知识工作台：整理资料并获得带出处引用的回答**

Knovum 是一款本地优先的桌面应用，用于收集笔记、网页、视频、录音、PDF、Office 文档、图片和代码，在无限画布上组织，支持六类知识对象（Concept/Question/Claim/Evidence/Experiment/Decision）及其关系连接。搜索用 Qwen3 嵌入与 LanceDB 在本机运行混合关键词与向量检索；提问的回答带指向原文页码/时间戳/标题的引用，源变更后引用可脱离而非静默失效。转录、OCR、语音合成等能力本地运行，回答与生成任务可接云模型或本地端点。提供 macOS/Windows 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答引用绑定到源位置（PDF 页码、录音时间范围、笔记标题）
- 混合关键词与向量检索本机运行，基于 Qwen3 嵌入与 LanceDB
- Whisper 本地转写录音并支持全局快捷键系统级听写
- loopback-only MCP server 暴露 Space，支持 ACP 桌面 Agent 接入

## 适用场景

- 把论文、网页、视频等研究资料集中到一个画布管理
- 对本地资料提问并核验回答的原文出处
- 从选中材料生成文档、图片、视频或配音并保留来源记录
- 本地离线转写录音、OCR 文档而无需 AI 账号

## 场景标签

`知识库管理` `语音识别` `OCR` `语音合成` · 领域:内容生成

## 证据(README 行号)

> L25: Knovum is a **local-first desktop workspace for gathering, exploring, and creating with your own knowledge**.
> L39: - **Ask questions and check the answer.** Search by keyword or meaning, ask a connected AI model about your materia
> L113: **OpenAI · Anthropic · Google Gemini · DeepSeek · Qwen · Zhipu · Moonshot · Doubao · MiniMax · StepFun · SiliconFl

## 星数曲线

```mermaid
xychart-beta
    title "madebyzan/knovum 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 29 --> 128
    line [37, 44, 46, 47, 50, 56, 58, 60, 62, 63, 64, 67, 79, 90, 92, 93, 95, 97, 101, 120, 120]
```

2026-11-08 37 → 2026-12-08 120（+83）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 mid · 依据 README sha `ce315c4e82fb` · [字段定义](../../DATASET.md)*
