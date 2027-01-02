# SasanLabs/LLMForge

⭐ 23 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/SasanLabs/LLMForge) · 组织维护

**面向安全学习者的 LLM 漏洞实验场：攻破真实本地模型**

OWASP VulnerableApp 的 AI/LLM 漏洞模块，是一个故意存在漏洞的 FastAPI 应用，接入 VulnerableApp-facade 生态。通过 docker-compose 启动本地 Ollama 运行真实模型（非模拟），提供 7 个实验：提示注入、间接提示注入、LLM 编排的 BOLA、RAG 污染、RAG 敏感数据泄露、无界消费、跨租户记忆泄露，每个实验含递进式难度关卡并映射 OWASP LLM Top 10。声明仅限教育与防御性安全研究用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 个漏洞实验、递进式关卡，映射 OWASP LLM Top 10 等条目
- 每个关卡对接真实本地运行的 LLM（Ollama），非模拟响应
- 声明式装饰器框架定义关卡，自动生成 UI 与漏洞清单
- 通过 VulnerableApp-facade 与 Java/JSP/PHP 漏洞应用共享入口

## 适用场景

- 安全研究人员练习对 LLM 集成系统的攻击手法
- 防御方了解提示注入、RAG 污染等漏洞模式及其加固方式
- 为 LLM 应用安全课程提供可动手操作的实验环境

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6: It's a deliberately vulnerable FastAPI application that plugs into the existing VulnerableApp-facade ecosystem — the
> L41: The repo's `docker-compose.yml` brings up the Ollama and LLMForge — behind a single nginx facade

## 星数曲线

```mermaid
xychart-beta
    title "SasanLabs/LLMForge 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 24
    line [16, 17, 18, 19, 20, 21, 23, 23]
```

2026-12-04 16 → 2027-01-02 23（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e1e0a6ddf2e4` · [字段定义](../../DATASET.md)*
