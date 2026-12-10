# EnzoGitHub27/datapizza-streamlit-interface

⭐ 42 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/EnzoGitHub27/datapizza-streamlit-interface) · [官网](https://deepaiug.vercel.app) · 组织维护

**面向非技术用户的本地/云端 LLM 聊天界面，含 RAG 与隐私保护**

DeepAiUG 社区的 Streamlit 界面，基于 Datapizza AI 库构建，用于与本地（Ollama）、远程主机和云端 LLM 对话。提供多轮对话、流式输出、Markdown/JSON/PDF 导出、对本地文档与 Obsidian/LogSeq/Notion vault 的 RAG 知识库、多 wiki 支持、苏格拉底式提问按钮。隐私机制包括可选的混合环境：文本发送到云模型前经 rizzo-pii 本地替换个人数据（默认关闭），图像 vision 仅限本地模型。提供 Windows/Mac/Linux 一键安装脚本，面向无技术背景用户。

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

- 多 provider：Ollama 本地、Remote host、OpenAI 云端，Anthropic/Google 需额外安装包
- RAG 知识库支持本地文档、多 wiki 与 Obsidian/LogSeq/Notion vault，v1.17 起支持多索引共存
- 可选混合环境：rizzo-pii 在云端请求前本地替换个人数据，默认关闭
- Vision 仅限本地模型（LLaVA、Moondream），图像不上传云端

## 适用场景

- 不写代码地在本地运行一个带知识库的聊天界面
- 对 Obsidian vault 和本地文档做问答检索
- 向云端模型提问时本地替换个人敏感信息

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L3: > Interfaccia Streamlit modulare per interagire con LLM locali (Ollama), remoti e cloud.
> L42: - 🤖 **Multi-provider**: Ollama (locale), Remote host, Cloud (OpenAI; Anthropic e Google con pacchetti aggiuntivi; e
> L48: - 📚 **Knowledge Base RAG** - Interroga documenti locali e wiki!

## 星数曲线

```mermaid
xychart-beta
    title "EnzoGitHub27/datapizza-streamlit-interface 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-11-11 42 → 2026-12-10 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a001b4527941` · [字段定义](../../DATASET.md)*
