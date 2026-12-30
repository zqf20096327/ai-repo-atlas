# kamjin3086/chatless

⭐ 312 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kamjin3086/chatless) · [官网](https://kamjin3086.github.io/chatless) · 个人维护 · 中文 README

**本地优先的桌面 AI 聊天客户端，含 RAG 知识库**

基于 Tauri 2.0 与 Next.js 的桌面聊天应用，支持接入 OpenAI、Anthropic、DeepSeek 等云端服务或 Ollama、LM Studio 本地模型；提供文档解析（PDF/Word/Markdown）、向量检索 RAG 知识库、Vision 图像理解、agent 运行时与技能系统、MCP 工具集成与 Prompt 管理；数据本地存储，并支持 WebDAV 同步提示词、技能与提供商配置（API 密钥除外）。Windows/macOS/Linux/Android 提供安装包，Windows 部分环境需 VC++ 运行库。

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

- 多提供商接入：云端服务与 Ollama、LM Studio 本地模型
- 本地 RAG 知识库，支持 PDF、Word、Markdown 文档解析
- 内置 agent 运行时与技能系统，可扩展 MCP 工具
- WebDAV 多设备同步，API 密钥不参与同步

## 适用场景

- 在桌面端与多种云端或本地大模型对话
- 把本地文档建成知识库用 RAG 提升回答准确性
- 离线或注重隐私的场景下使用本地模型聊天
- 用技能系统和 MCP 扩展模型处理文件与轻量编码任务

## 场景标签

`聊天机器人` `RAG` `文档解析` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  基于 Tauri 2.0 与 Next.js 的本地优先 AI 聊天客户端
> L18: chatless 是一个桌面 AI 聊天客户端，支持接入多种云端 AI 服务（OpenAI、Anthropic、DeepSeek 等）或本地模型（Ollama、LM Studio）。数据完全存储在本地，支持文档解析与向量检索（RA
> L27: - 本地 RAG 知识库 - 向量检索提升回答准确性

## 星数曲线

```mermaid
xychart-beta
    title "kamjin3086/chatless 星数(近 12 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-27", "2026-12-30"]
    y-axis "stars" 307 --> 313
    line [310, 309, 310, 308, 309, 311, 310, 309, 310, 311, 312, 312]
```

2026-12-01 310 → 2026-12-30 312（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a3f2318155c1` · [字段定义](../../DATASET.md)*
