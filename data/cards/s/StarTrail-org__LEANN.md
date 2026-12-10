# StarTrail-org/LEANN

⭐ 13,868 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/StarTrail-org/LEANN) · [官网](https://arxiv.org/abs/2506.08276) · 组织维护 · 中文 README

**本地个人设备上省97%存储的RAG向量数据库与应用**

LEANN 是一个向量数据库及配套 RAG 工具，通过图结构选择性重计算嵌入并配合剪枝，不存储全部嵌入向量以减少存储占用。提供 LeannBuilder/LeannSearcher/LeannChat API 与 CLI，可对文档、邮件、浏览器历史、微信/iMessage 聊天记录、代码库等建立索引并检索问答，支持 MCP 服务接入 Claude Code。生成与嵌入模型可通过 OpenAI 兼容接口连接 Ollama、vLLM 等本地引擎或多家云服务，Python 包发布于 PyPI，macOS 14 及以下需从源码构建或固定旧版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图式选择性重计算替代存储全部嵌入，节省存储空间
- 声明式 Python API（LeannBuilder/LeannSearcher/LeannChat）与 CLI
- 数据源覆盖文档、Apple Mail、微信、iMessage、ChatGPT/Claude 记录及 MCP 实时数据
- 兼容 OpenAI 接口格式的 LLM 与嵌入服务商，含本地推理引擎列表

## 适用场景

- 在笔记本上对个人文件、邮件、聊天记录做本地语义检索问答
- 为 Claude Code 提供语义搜索 MCP 服务替代关键词检索
- 给编码 agent 建立代码库语义索引以提升相关代码召回
- 离线/无云端环境下搭建私有 RAG 问答

## 场景标签

`RAG` `向量数据库` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L32: LEANN is an innovative vector database that democratizes personal AI. Transform your laptop into a powerful RAG sys
> L171: from leann import LeannBuilder, LeannSearcher, LeannChat
> L185: LEANN supports many LLM providers for text generation (HuggingFace, Ollama, Anthropic, and Any OpenAI compatible A

## 星数曲线

```mermaid
xychart-beta
    title "StarTrail-org/LEANN 星数(近 21 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10"]
    y-axis "stars" 13785 --> 13875
    line [13792, 13795, 13797, 13799, 13801, 13803, 13806, 13805, 13808, 13811, 13813, 13816, 13843, 13842, 13845, 13847, 13850, 13855, 13854, 13856, 13868]
```

2026-11-11 13,792 → 2026-12-10 13,868（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `72320956e7de` · [字段定义](../../DATASET.md)*
