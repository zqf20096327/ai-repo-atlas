# devemree/Agents-Notebooks

⭐ 15 · Jupyter Notebook · Apache-2.0 · 推送 2026-11-27 · [GitHub](https://github.com/devemree/Agents-Notebooks) · [官网](https://emredeveloper.vercel.app/) · 个人维护

**Agent 库学习笔记本合集：多个 agent 框架与工具的使用示例**

收录多个 agent 系统与 LangGraph 工作流示例的笔记本仓库，用于学习各类 agent 库的用法。项目包括本地 Rust agent（Unsloth/Ollama/vLLM 后端）、YouTube 转录问答 RAG agent、CSV 多 agent 分析、多 agent 编排（A2A）、MongoDB 自然语言查询、tool calling 教学示例等。每个子项目附 Quickstart 命令，需按项目配置 Gemini/Groq API key 或本地 LM Studio。以 Python 为主，含一个 Rust 子项目，通过 git clone 与 pip 安装依赖运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖 LangGraph、Agno、Phidata、AgentScope、BeeAI 等多个 agent 框架的示例
- 含本地 LLM 集成示例（Ollama、LM Studio、Unsloth Studio、vLLM）
- tool calling 项目同时演示手动实现与生产 API 两种方式
- 每个子项目提供 Quickstart 命令与功能说明

## 适用场景

- 学习 LangGraph 的状态图、记忆与分支等用法
- 参考如何将 agent 接入本地 LLM 运行时
- 了解多 agent 编排与 tool calling 的实现方式

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository showcases multiple agent systems and LangGraph workflow examples built with modern AI tooling. All p
> L143: Examples built with the LangGraph library for building stateful, multi-actor applications.
> L209: Educational project demonstrating tool calling with Google's Gemini AI. Shows both manual (educational) and produc

## 星数曲线

```mermaid
xychart-beta
    title "devemree/Agents-Notebooks 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-04 15 → 2027-01-02 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9a34bc95457f` · [字段定义](../../DATASET.md)*
