# msu-denver/bili-core

⭐ 15 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/msu-denver/bili-core) · [官网](https://c3-lab.org/) · 组织维护

**面向开发者的 LLM 应用构建与测试框架（单/多智能体+对抗安全测试）**

BiliCore 是一个领域无关的开源框架，包含三个组件：IRIS 提供单智能体编排，节点式工作流覆盖角色注入、工具执行、记忆管理与响应规范化，支持 18 类供应商 118 种模型配置、运行中切换模型与跨会话状态持久化；AETHER 用声明式 YAML 定义多智能体系统并编译为 LangGraph 工作流，提供 7 种工作流类型与 6 种通信协议；AEGIS 基于 AETHER 做多智能体系统的对抗安全测试，含 7 类测试套件与 3 层检测。服务经 Docker 容器运行，含 Flask API 与 Streamlit UI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- IRIS 单智能体编排：118 个模型配置覆盖 18 类供应商，支持 API/CLI/本地三类接入与 Fallback 链
- AETHER 声明式 YAML 定义多智能体系统，编译为 LangGraph 工作流（7 种工作流、6 种通信协议）
- AEGIS 对抗安全测试：7 类测试套件（提示注入、越狱、记忆投毒等）与 3 层检测
- 多模态输入与解码期 schema 约束的结构化输出

## 适用场景

- 构建接入多家 LLM 供应商的单智能体 RAG/工具调用应用
- 用 YAML 声明式定义并运行多智能体协作系统
- 对多智能体系统做提示注入等对抗安全测试
- 研究中途切换底层模型并持久化会话状态

## 场景标签

`Agent 框架` `多智能体` `RAG` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L10: **BiliCore** is an open-source, domain-agnostic framework for building and testing LLM-powered applications. It pro
> L41: AETHER lets you define multi-agent systems (MAS) in YAML and compile them into executable LangGraph workflows. Each

## 星数曲线

```mermaid
xychart-beta
    title "msu-denver/bili-core 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `53825420f6eb` · [字段定义](../../DATASET.md)*
