# OpenVie/OpenVie

⭐ 24 · Java · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/OpenVie/OpenVie) · 组织维护

**开源业务应用构建平台：声明式 JSON 清单生成企业内部应用并内置 RAG**

OpenVie 是构建、运行和扩展企业内部业务应用的开源框架：headless 核心提供身份、API 网关、数据、工作流、事件、审计与分析，BizApp 层将 bizapp.v1 JSON 清单转换为可运行的应用（表单、登记、报告、审批流）。内置 RAG 支持企业知识库文档问答（PDF/DOCX/表格等，带引用）与 BizApp 记录上的应用内助手，AI 可从聊天记录起草清单。技术栈为 Spring Boot + FastAPI + Next.js，通过 Docker Compose 自托管部署，模型经本机 Ollama 运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 bizapp.v1 JSON 清单生成表单、报告与审批流，无需逐应用新建后端
- 内置 RAG：文档问答带引用，回答前校验文档权限
- AI 起草 BizApp 清单；助手建议、人做决策
- 自托管部署：Docker Compose + APISIX + Keycloak + 本地 Ollama

## 适用场景

- 为企业内部流程搭建表单、审批与报表应用

## 场景标签

`工作流自动化` `RAG` `文档问答` `聊天机器人` · 领域:效率与自动化

## 证据(README 行号)

> L19: OpenVie is an open-source framework for building, running, and extending internal business applications. It combine
> L21: RAG is part of the core and serves two jobs: document Q&A over enterprise knowledge bases, and context for in-app a
> L55: |**Tier 2 — H-P-D-I capability space**|Where a workspace assembles the interface and operates installed apps|`front

## 星数曲线

```mermaid
xychart-beta
    title "OpenVie/OpenVie 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-12-02", "2026-12-07", "2026-12-09", "2026-12-23", "2026-12-24", "2026-12-26"]
    y-axis "stars" 9 --> 25
    line [10, 11, 19, 20, 21, 24, 24]
```

2026-11-27 10 → 2026-12-26 24（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f071a2495dfc` · [字段定义](../../DATASET.md)*
