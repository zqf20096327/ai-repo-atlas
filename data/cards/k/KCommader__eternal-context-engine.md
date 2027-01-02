# KCommader/eternal-context-engine

⭐ 5 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/KCommader/eternal-context-engine) · 个人维护

**给各类 AI 客户端提供本地共享长期记忆的 MCP 服务**

ECE 在本地运行一个引擎，把用户的决策、偏好与事实以纯 Markdown 笔记存入 vault，并用 LanceDB 索引；AI 通过 MCP（本机或网络）或 REST API 调用 store、search_memory、bootstrap_agent、record_handoff 等工具读写同一份记忆。Claude Code/Grok/Codex 等各有一条 setup-ai 命令写入配置。自带窗口可查看、提问、更正和一键遗忘，兼容 Obsidian。检索按语义、精确词与日期进行，搜索模型跑在 ONNX Runtime 上，不需 PyTorch 和显卡。压缩前自动保存对话，压缩后 AI 重新读取原始笔记。网页版 ChatGPT 等无法连接本机程序。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多个 AI 客户端（Claude、Grok、Gemini、Codex 等）共享同一 vault 记忆
- 纯 Markdown 本地存储，可读可编辑，无云、无订阅
- 语义+精确词+日期三路检索，跨语言查询
- 压缩前自动保存对话、压缩后 bootstrap_agent 重新读取原文

## 适用场景

- 长期编码项目跨会话保留架构决策与约束
- 几个 AI 助手共用一份个人偏好与事实记忆
- 家用服务器/NAS 上给全家多台电脑提供一份共享记忆
- 作为自己程序里的检索（RAG）部分

## 场景标签

`Agent 记忆` `RAG` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L19: **ECE fixes the memory part.** It gives your AI a permanent, searchable long-term memory, stored on your computer a
> L153: |**MCP on the same computer**|Claude, Grok, Gemini CLI, Codex, Cursor, Zed|One command, below. The AI program star
> L157: MCP is an open protocol for giving tools to an AI. Any program that speaks it gets your vault, with the tools list

## 星数曲线

```mermaid
xychart-beta
    title "KCommader/eternal-context-engine 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `36aa8e9c0510` · [字段定义](../../DATASET.md)*
