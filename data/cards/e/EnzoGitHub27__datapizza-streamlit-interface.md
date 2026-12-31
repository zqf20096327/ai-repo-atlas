# EnzoGitHub27/datapizza-streamlit-interface

⭐ 42 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/EnzoGitHub27/datapizza-streamlit-interface) · [官网](https://deepaiug.vercel.app) · 组织维护

**面向非技术用户的本地/云端 LLM Streamlit 聊天界面，支持 RAG 与隐私保护**

DeepAiUG 社区的开源项目：基于 Datapizza AI 的 Streamlit 界面，用于与本地（Ollama）、远程主机和云端 LLM 对话。功能包括多轮对话与流式输出、对话持久化与多格式导出、对本地文档和 Obsidian/LogSeq/Notion vault 的 RAG 知识库（基于 ChromaDB，支持增量更新、断点续传）、苏格拉底式提问按钮、仅限本地的图片视觉输入。v1.16.0 起提供可选、默认关闭的混合环境：文本送云端前经本地 rizzo-pii 程序以占位符替换个人数据。Windows/macOS/Linux 提供一键安装脚本，无技术要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 provider：Ollama 本地、Remote host（llama.cpp 兼容 OpenAI 端点）、云（OpenAI；Anthropic/Google 需额外包）
- RAG 知识库：增量索引、中断恢复、旧索引磁盘清理
- 可选隐私混合环境：rizzo-pii 送云端前替换个人信息
- Obsidian/LogSeq/Notion vault 与 MediaWiki/DokuWiki 接入

## 适用场景

- 本地运行 LLM 并对自己的文档/vault 做问答
- 个人数据需要脱敏后再调用云端模型的对话
- 非技术用户一键安装的本地 AI 聊天界面
- 管理多台本地机器上的 Ollama/llama-server 模型列表

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: > Interfaccia Streamlit modulare per interagire con LLM locali (Ollama), remoti e cloud.
> L42: - 🤖 **Multi-provider**: Ollama (locale), Remote host, Cloud (OpenAI; Anthropic e Google con pacchetti aggiuntivi; e
> L48: - 📚 **Knowledge Base RAG** - Interroga documenti locali e wiki!

## 星数曲线

```mermaid
xychart-beta
    title "EnzoGitHub27/datapizza-streamlit-interface 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 40 --> 43
    line [42, 41, 42, 42]
```

2026-12-02 42 → 2026-12-31 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c1b058d72012` · [字段定义](../../DATASET.md)*
