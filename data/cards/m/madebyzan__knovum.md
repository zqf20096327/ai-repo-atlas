# madebyzan/knovum

⭐ 271 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/madebyzan/knovum) · [官网](https://knovum.app) · 个人维护 · 中文 README

**本地优先的 AI 知识工作台：汇聚笔记与文件并生成带引用的回答**

面向个人研究者与学习者的桌面应用，将笔记、网页、视频、录音、PDF、Office 文档等资料汇入无限画布，支持六类知识对象（Concept/Claim/Evidence 等）与关系连接。检索采用 Qwen3 嵌入加 LanceDB 的混合关键词/向量搜索，全部在本机运行；录音可本地转写并带说话人标签，Whisper 提供系统级听写。AI 回答附引用并可回跳到源文页码或时间戳，源变更时引用可脱钩。通过回环 MCP 服务器暴露 Space 给桌面 Agent，支持 ACP 协议接入外部 Agent。提供 macOS/Windows 安装包与 Homebrew 安装方式，MIT 许可。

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

- 混合关键词与向量搜索在本机运行（Qwen3 embeddings + LanceDB）
- AI 回答带引用，可回跳到 PDF 页码、录音时间戳或笔记标题
- 回环 MCP 服务器与 OAuth 2.1 签名接入兼容桌面 Agent（ACP 协议）
- 数据本地存储，无账号无云服务，模型文件按需下载并校验 SHA-256

## 适用场景

- 把分散的笔记和文献整理成带引用的可查证问答库
- 在本地画布上组织研究资料并做结构化知识管理
- 离线转写录音并用本地模型检索自己的资料库

## 场景标签

`知识库管理` `知识图谱` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L26: Knovum is a **local-first desktop workspace for gathering, exploring, and creating with your own knowledge**.
> L32: Your library lives on your machine. There is no Knovum account or Knovum cloud. Search, transcription, OCR, and oth
> L92: Knovum includes a Builtin Agent that can plan with todos, research your Space read-only, and make changes through v

## 星数曲线

```mermaid
xychart-beta
    title "madebyzan/knovum 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 76 --> 288
    line [93, 95, 97, 101, 120, 161, 193, 200, 202, 203, 209, 216, 219, 226, 228, 230, 231, 233, 234, 236, 238, 239, 240, 243, 263, 271, 271]
```

2026-12-03 93 → 2027-01-02 271（+178）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `cf0e4af27e60` · [字段定义](../../DATASET.md)*
