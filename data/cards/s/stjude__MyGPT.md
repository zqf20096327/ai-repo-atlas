# stjude/MyGPT

⭐ 16 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/stjude/MyGPT) · [官网](https://mydatamygpt.com) · 组织维护

**自托管的隐私优先 RAG 问答平台，带来源引用与置信度指标**

由 St. Jude 维护的开源 RAG 流水线，让用户对精选出版物库或视频/音频讲座内容提问，生成带来源引用的回答并提供实时置信度指标。架构分三部分：ReactJS 前端 UI、Python Django 后端、LLM 服务层（默认 Ollama，可选 vLLM+TEI 或付费 OpenAI 托管 API 兜底）。可部署于个人电脑、GPU 服务器/VM 或 Azure 云；桌面安装包已发布但 macOS 签名公证仍在进行中。配套论文发表于 Nature Communications，GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对精选文献/讲座库提问，回答附来源引用与置信度指标
- 默认 Ollama 本地推理，支持 vLLM+TEI 自托管与 OpenAI 托管兜底
- 提供个人电脑、GPU 服务器/VM、Azure 三类部署路径与桌面安装包
- Docker Compose 编排，环境变量模板分离密钥配置

## 适用场景

- 在本地或自有服务器上对文献库做隐私优先的问答
- 科研团队搭建内部文献综述与学习助手
- 用 GPU 服务器或 Azure 部署多 VM 生产环境

## 场景标签

`RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L36: ChatGPT has revolutionized creative occupations, but tasks requiring factual backing suffer from generalized models
> L53: 3. <ins>LLM provider</ins>: Ollama is the recommended default for generation and embeddings. vLLM and Hugging Face 

## 星数曲线

```mermaid
xychart-beta
    title "stjude/MyGPT 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-29"]
    y-axis "stars" 10 --> 17
    line [11, 12, 14, 15, 16, 16]
```

2026-12-09 11 → 2026-12-29 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5cc32222b55d` · [字段定义](../../DATASET.md)*
