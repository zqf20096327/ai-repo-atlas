# spring-petclinic/spring-petclinic-ai

⭐ 41 · Java · Apache-2.0 · 推送 2026-11-22 · [GitHub](https://github.com/spring-petclinic/spring-petclinic-ai) · 组织维护

**为宠物诊所示例应用加入自然语言对话机器人的分叉**

Spring Petclinic 示例应用的一个分叉，集成基于 Spring AI 的聊天机器人，用户可用自然语言查询和操作诊所数据（列出主人、按专长查兽医、为宠物添加记录等）。通过 Maven/Gradle profile 在三种 LLM 提供方之间切换：OpenAI（默认）、Azure OpenAI、Ollama（部分支持）。运行需 Java 17+，默认使用内存数据库 H2，可切换 MySQL/PostgreSQL 持久化配置，支持构建容器镜像运行。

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

- 通过 Maven profile 在 OpenAI/Azure OpenAI/Ollama 间切换 LLM 提供方
- 基于 Spring AI 的聊天机器人，自然语言查询与操作诊所数据
- 支持 Maven 与 Gradle 两种构建方式及 Spring Boot 容器镜像构建
- 默认 H2 内存数据库，提供 MySQL/PostgreSQL 持久化配置

## 适用场景

- 作为学习 Spring AI 集成 LLM 的示例工程
- 体验宠物诊所管理系统的自然语言交互
- 作为搭建带聊天机器人的 Spring Boot 应用的起点

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L7: Thanks to the work of Oded Shopen, a chatbot using **Generative AI** has been added to the famous Spring Petclinic a
> L8: This fork uses the **Spring AI project** and currently supports **OpenAI** or **Azure's OpenAI** as the **LLM provid
> L24: Spring Petclinic currently supports **OpenAI** or **Azure's OpenAI** or **Ollama** (partial support) as the LLM pro

## 星数曲线

```mermaid
xychart-beta
    title "spring-petclinic/spring-petclinic-ai 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-16", "2026-12-19", "2026-12-22"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-11-23 39 → 2026-12-22 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d18f8161ecf8` · [字段定义](../../DATASET.md)*
