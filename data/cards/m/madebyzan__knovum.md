# madebyzan/knovum

⭐ 216 · Rust · MIT · 推送 2026-12-15 · [GitHub](https://github.com/madebyzan/knovum) · [官网](https://knovum.app) · 个人维护 · 中文 README

**本地优先的 AI 知识工作台：把笔记/PDF/录音变成带出处的答案与产出**

面向个人研究者、学习者和创作者的本地优先桌面知识工作台。将笔记、网页、视频、录音、PDF、Office 文件等收集到无限画布上，支持六类知识对象（概念/问题/主张/证据/实验/决策）与关系连接；混合关键词与向量检索（Qwen3 embeddings + LanceDB），提问的回答附带可定位到页码/时间戳/标题的引用，且引用绑定来源版本。录音本地转录（Whisper）、OCR、语音合成、图像工具可在设备端运行；回答与生成任务可接云端提供商、本地端点或经 ACP/MCP 的桌面 Agent。提供 macOS/Windows 安装包，源码可自行构建。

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

- 回答引用可回溯到 PDF 页码、录音时间范围或笔记标题，并随来源版本更新而脱钩提示
- 本地优先：无账号无云服务，编辑、语义检索、转录、OCR、语音合成可在设备端运行
- Qwen3 embeddings + LanceDB 的本地混合检索；模型文件经 SHA-256 校验下载
- 内置 Agent 与 loopback MCP 服务器，支持 ACP 桌面 Agent 接入

## 适用场景

- 把散落的资料整理到一张画布上并建立结构化知识网络
- 对自己收集的资料提问并核验引用出处
- 本地转录会议录音并生成带来源记录的文档/字幕/配音

## 场景标签

`知识库管理` `知识图谱` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L25: Knovum is a **local-first desktop workspace for gathering, exploring, and creating with your own knowledge**.
> L31: Your library lives on your machine. There is no Knovum account or Knovum cloud. Search, transcription, OCR, and oth
> L91: Knovum includes a Builtin Agent that can plan with todos, research your Space read-only, and make changes through v

## 星数曲线

```mermaid
xychart-beta
    title "madebyzan/knovum 星数(近 22 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 40 --> 232
    line [56, 58, 60, 62, 63, 64, 67, 79, 90, 92, 93, 95, 97, 101, 120, 161, 193, 200, 202, 203, 209, 216]
```

2026-11-17 56 → 2026-12-16 216（+160）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `d2ff6d4f0bf2` · [字段定义](../../DATASET.md)*
