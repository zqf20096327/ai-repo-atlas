# Kohaku-Lab/KohakuTerrarium

⭐ 604 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/Kohaku-Lab/KohakuTerrarium) · [官网](https://terrarium.kohaku-lab.org/) · 组织维护 · 中文 README

**让 AI agent 团队独立运行的框架：生物、生态箱与宿主机**

KT 在本地电脑、服务器或手机上运行单个或成队的 AI agent，每个 agent 称为 creature，拥有自己的工具、记忆、子 agent 和触发器；creature 之间通过 channel 协作、生成帮手、跨队加入。框架层面允许用配置文件、Python 或自然语言替换 creature 的每个组成部分。提供浏览器/终端/VS Code/桌面应用/Android 多种界面，安装脚本自动连接模型并开启首个会话，支持订阅、API key 或本地模型接入，内置沙箱、花费限额与审批机制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- creature/terrarium/laboratory 三层抽象：agent、团队与跨机分布
- 本地模型接入：Ollama、LM Studio、vLLM、llama.cpp、SGLang 等
- channels/output wires/spawning 组成可运行时变更的团队图
- Karyo 内核以 Python/TypeScript/Rust/C 库形式提供 agent 循环

## 适用场景

- 多 agent 分工协作完成软件工程或研究任务
- 把训练类任务放到带显卡的机器、写作任务放在笔记本，一队跨机运行
- 用定时触发器让 agent 每日自动执行巡检
- 以 MCP 服务器形式让 ChatGPT、Claude 在指定文件夹内工作

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L17: KohakuTerrarium (KT) runs AI agents, alone or as teams, on your computer, your server or your phone. Each agent is 
> L19: KT is a framework as well: every part of a creature and every step of its turn can be replaced, by a config file, i
> L127: - **On your own computer**: Ollama, LM Studio, vLLM, llama.cpp, SGLang, MLX LM and four others. KT finds the ones 

## 星数曲线

```mermaid
xychart-beta
    title "Kohaku-Lab/KohakuTerrarium 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 553 --> 604
    line [557, 558, 559, 560, 561, 562, 563, 565, 566, 567, 568, 572, 573, 584, 597, 600, 600]
```

2026-12-04 557 → 2027-01-02 600（+43）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `962b4f9314cf` · [字段定义](../../DATASET.md)*
