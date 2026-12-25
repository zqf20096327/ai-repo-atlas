# amiralewis774/h2ogpt

⭐ 182 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/amiralewis774/h2ogpt) · [官网](https://amiralewis774.github.io/h2ogpt/) · 个人维护

**Windows 本地 LLM 服务器：基于自有文档的私有问答**

面向需要在本地运行私有聊天机器人的团队，H2ogpt 以 Windows 10/11 本地 LLM 服务器形式提供文档问答：通过嵌入管线对文档（PDF）建立索引并检索，Web UI 中提问并返回带来源引用的回答。功能包括监视文件夹自动重索引、按项目分集合管理、批次上传、上下文裁剪、文档查看器与相似度分数的来源面板、聊天记录导出 markdown、按集合保存分块配置。安装方式为下载安装包，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入管线对自有文档建立索引并检索回答，附来源引用面板
- 监视文件夹自动重索引与按项目分集合的索引管理
- 批次上传、上下文裁剪、文档查看器与相似度分数
- 聊天记录导出 markdown 与按集合保存分块配置

## 适用场景

- 在内网环境对合同条款、安全手册等文档提问
- 为工程咨询团队搭建不外传的文档聊天机器人
- 按项目维护独立文档集合并交接分块配置

## 场景标签

`聊天机器人` `文档问答` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L1: H2ogpt - Private Document Q&A Server for Windows 10/11
> L5:  H2ogpt, local LLM server, private chatbot, document retrieval, embeddings
> L25: Most mornings start by dropping new PDFs into a watched folder and letting H2ogpt re-index them with its embedding 

## 星数曲线

```mermaid
xychart-beta
    title "amiralewis774/h2ogpt 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 38 --> 195
    line [51, 182]
```

2026-12-24 51 → 2026-12-25 182（+131）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `e3ef9bec9a77` · [字段定义](../../DATASET.md)*
