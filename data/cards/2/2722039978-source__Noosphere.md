# 2722039978-source/Noosphere

⭐ 54 · Go · 推送 2026-12-29 · [GitHub](https://github.com/2722039978-source/Noosphere) · [官网](https://github.com/2722039978-source/Noosphere/releases/latest) · 个人维护 · 中文 README

**面向 Windows/Linux 桌面的本地优先 AI 项目工作台**

本地优先的 AI 项目工作台：每个项目绑定目录，提供对话、任务、项目记忆和资料索引。本地模型可导入 GGUF 并在应用内启动 llama-server，云端支持 DeepSeek/OpenAI/Claude/Gemini 及 OpenAI 兼容 API；支持多模型协作分工、附件引文定位、Agent 在工作副本内改代码并在审批后写回。桌面安装包面向 Windows x64 与 Linux x64，数据可备份为快照恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 导入 GGUF 本地模型，应用内发现、启动和验证本地引擎
- 多模型协作：同一对话中多个模型按角色分工
- Agent 任务在独立工作副本内修改，支持审阅差异、审批与撤销本轮改动
- 对话回答带引文，检查器显示附件节选与行号

## 适用场景

- 接手陌生项目，用索引和对话找代码入口
- 把需求文档、日志拖进对话提问并核对出处
- 让 Agent 补回归用例、修 bug 后审阅差异再写回
- 保存项目约定为长期记忆

## 场景标签

`AI 助手` `Agent 记忆` `RAG` `模型量化` · 领域:Agent 开发

## 证据(README 行号)

> L9: Noosphere 是本地优先的 AI 项目工作台。每个项目有自己的对话、任务、记忆和资料。重新打开目录后，可以沿着原来的会话和任务继续工作。
> L103: 本地模型可使用已安装的 Ollama、LM Studio 或受支持的便携 llama.cpp 环境。安装包提供桌面程序和内置服务，模型权重通过对应引擎获取。云端对话可接入 DeepSeek、OpenAI、Claude、Gemin

## 星数曲线

```mermaid
xychart-beta
    title "2722039978-source/Noosphere 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-05", "2027-01-01"]
    y-axis "stars" 52 --> 55
    line [53, 54, 54]
```

2026-12-03 53 → 2027-01-01 54（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `443a978d38e0` · [字段定义](../../DATASET.md)*
