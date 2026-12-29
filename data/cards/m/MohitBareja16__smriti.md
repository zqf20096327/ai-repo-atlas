# MohitBareja16/smriti

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/MohitBareja16/smriti) · 个人维护

**本地优先的个人文档 RAG 助手：带页码引用回答笔记**

运行在本机的 AI 问答助手，读取用户的笔记、书籍、试卷与个人文档并按页码引用作答。采用 System 1/System 2 双路径：简单问题由事实匹配直接回答、不调用模型；复杂问题升级为检索-回答 agent。内置注入检测、grounding 校验与隐私数据屏蔽，个人文档以 AES-256 加密存储于本地；提供 trace、audit 与 eval 命令。完整生成答案需配合 Ollama 本地模型，否则以离线摘句模式运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- System 1 快速路径无需 AI 模型即可回答部分问题
- System 2 agent 检索文档并给出页码来源引用
- 注入指令检测、grounding 校验与私有数据屏蔽
- trace/audit/evals 内建可观测与评测

## 适用场景

- 用本地笔记和讲义备考提问并核对页码出处
- 管理证书、成绩单等加密个人文档并按需检索
- 本地隐私环境运行 RAG，不上传任何云端服务

## 场景标签

`RAG` `文档问答` `LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: **Smriti** (स्मृति, Sanskrit for *"memory"*) is a free, private AI assistant for your **notes, books, past papers an
> L12: - 🧠 **Slow:** harder questions like *"Explain deadlock from my OS notes"* go to an AI agent that searches your file
> L130: Smriti is also a research project: **can a fast, calibrated "System 1" answer and guard most questions, and call t

## 星数曲线

```mermaid
xychart-beta
    title "MohitBareja16/smriti 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `374c80a3b4f5` · [字段定义](../../DATASET.md)*
