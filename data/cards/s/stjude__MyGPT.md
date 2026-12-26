# stjude/MyGPT

⭐ 16 · TypeScript · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/stjude/MyGPT) · [官网](https://mydatamygpt.com) · 组织维护

**隐私优先的自托管 RAG 平台：对文献库提问并给出带出处的答案**

面向策展文献与音视频讲座内容库的检索增强问答流水线，由 ReactJS 前端、Python Django 后端、LLM 服务三层组成；回答附来源引用并降低无依据内容，可运行于个人设备、GPU 服务器/VM 或 Azure。LLM 提供方按环境变量自动切换：配置 OPENAI_API_KEY 时启用 OpenAI，否则进入本地 Ollama 模式。桌面应用分发仍在推进中，macOS 安装包尚未签名公证；本地服务依赖 Docker 与 Ollama。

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

- 三层架构：ReactJS UI + Django 后端 + LLM 服务
- 支持 OpenAI Responses API 或本地 Ollama 两种 LLM 提供方
- 回答带来源引用与实时置信度指标
- 提供 macOS/Windows/Linux 桌面安装包（v1.1.0）

## 适用场景

- 对自己整理的文献库做带出处引用的问答
- 个人设备本地运行，数据不出本机
- 文献综述与学习场景的知识检索
- 在 GPU 服务器或 Azure 上托管部署

## 场景标签

`RAG` `文档问答` `科研工具` · 领域:知识与检索

## 证据(README 行号)

> L36: ChatGPT has revolutionized creative occupations, but tasks requiring factual backing suffer from generalized models
> L53: 3. <ins>LLM provider</ins>: Answers can be generated with the OpenAI Responses API (default: `gpt-6-luna`) or a loc
> L73: Provider selection is automatic: a non-empty `OPENAI_API_KEY` in `.env_backend` enables only OpenAI LLM and embeddi

## 星数曲线

```mermaid
xychart-beta
    title "stjude/MyGPT 星数(近 6 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-22", "2026-12-26"]
    y-axis "stars" 10 --> 17
    line [11, 12, 14, 15, 16, 16]
```

2026-12-09 11 → 2026-12-26 16（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `be540cca2e89` · [字段定义](../../DATASET.md)*
