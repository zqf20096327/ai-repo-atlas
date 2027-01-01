# barun-saha/kodeagent

⭐ 47 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/barun-saha/kodeagent) · [官网](https://kodeagent.readthedocs.io/en/latest/) · 个人维护

**给开发者的轻量级无框架 AI Agent 构建引擎**

KodeAgent 定位为嵌入更大系统的推理核心而非完整平台，支持 ReAct、CodeAct 与原生 Function Calling 三种范式，内置 Planner 与 Observer 机制监测循环/停滞并给出纠正反馈。基于 LiteLLM 实现模型无关切换，FunctionCallingAgent 针对 SLM 优化。默认跨任务无记忆，支持 Recurrent 模式与手动注入 Chat History。通过 pip 安装，代码执行可选 host 或 E2B 沙箱；README 明示项目处于活跃开发期、能力有限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 ReAct、CodeAct、Function Calling 三种 agent 范式
- 内置 Planner/Observer 自动纠错与循环检测
- 基于 LiteLLM，可在 Gemini/GPT/Claude/Ollama 间切换
- 内置 10 个工具（网络搜索、arXiv、YouTube 转录、图像生成等）并支持自定义 Python 函数工具

## 适用场景

- 在不引入大型框架的前提下为应用添加 agent 推理核心
- 用小型语言模型跑 Function Calling agent
- 让 agent 动态生成并执行 Python 代码完成复杂任务
- 通过 Langfuse/LangSmith 对 agent 运行做追踪观测

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L18: KodeAgent is a frameworkless, minimalistic approach to building AI agents. KodeAgent is designed to be the robust r
> L27: - **ReAct, CodeAct, and Function Calling:** KodeAgent supports ReAct, CodeAct, and native Function Calling paradigm
> L31: - **LLM Agnostic:** Built on LiteLLM, KodeAgent easily swaps between models (e.g., Gemini, GPT, and Claude) and pro

## 星数曲线

```mermaid
xychart-beta
    title "barun-saha/kodeagent 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-06", "2027-01-01"]
    y-axis "stars" 45 --> 48
    line [46, 47, 47]
```

2026-12-03 46 → 2027-01-01 47（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4280e7208373` · [字段定义](../../DATASET.md)*
