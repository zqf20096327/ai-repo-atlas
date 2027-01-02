# BovmantH/cn-company-research-agent

⭐ 16 · Python · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/BovmantH/cn-company-research-agent) · [官网](https://cn-company-research-agent.onrender.com/) · 个人维护 · 中文 README

**面向中国公司的中文多 Agent 深度调研 Web 服务**

基于 LangGraph 编排 10 节点 DAG 的公司调研工具：输入公司名后由 4 个并行 Researcher（公司、行业、财务、新闻）采集公开信息，经 Curator 相关性过滤（阈值 0.4）与 Enricher 补全，再由 Briefing 与 Editor 三段式 LLM 生成带来源引用的调研报告。后端 FastAPI + SSE 进度流，前端 React，支持用户自带 Key（BYOK）与服务端配置两种模式，任务默认驻留内存、MongoDB 可选持久化。运行要求 Python 3.11+ 与 Node.js 18+；工商司法专业数据为默认关闭的预览能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 节点 DAG 调研流水线：4 并行 Researcher + 串行后处理合成终稿
- 三段式 LLM 角色（Researcher/Briefing/Editor）按角色绑定模型
- 服务端支持 DeepSeek、Kimi、Qwen、GLM、MiniMax、MiMo 直连与 OpenRouter/OpenAI 兼容入口
- 用户自带 Key 任务级注入：不持久化、不写日志，支持事件游标重放的 SSE

## 适用场景

- 投资尽调前快速生成目标公司的中文调研报告
- BD 团队收集合作方业务、融资与新闻背景
- 竞品分析场景下按来源引用整理公开信息

## 场景标签

`多智能体` `金融量化` · 领域:Agent 开发

## 证据(README 行号)

> L21: 一个**多 Agent 架构**的中文公司调研工具：输入公司名称，自动产出面向投资、BD 和竞品分析场景的调研报告。项目基于 LangGraph 编排多个 AI 节点，按流水线采集、过滤并合成公开信息。
> L47: |AI 编排|LangGraph、LangChain、langchain-openai|十节点调研流水线、角色模型调用与任务级依赖注入|
> L93: 10 个节点的有向无环图（DAG），采用并行与串行混合编排：

## 星数曲线

```mermaid
xychart-beta
    title "BovmantH/cn-company-research-agent 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `c08117098ff0` · [字段定义](../../DATASET.md)*
