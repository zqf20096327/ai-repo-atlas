# xuyao-zhang/beichen-pi-desktop

⭐ 16 · JavaScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/xuyao-zhang/beichen-pi-desktop) · 个人维护 · 中文 README

**面向本地部署模型的 Windows 桌面 Agent 工作台**

北辰 Pi 是一款面向 Windows 的桌面智能体工作台，基于 Electron 构建，安装包内置 Node 运行时。它自动探测本机回环地址上的推理引擎（Ollama、LM Studio、llama.cpp、vLLM、SGLang）并一键接入，支持纯本地离线/混合/云端三档模式切换；提供三区 KV 缓存前缀编译与上下文透视、对话与文件检查点的分支回退、双模型对比竞技场、Git 工作树隔离的智能体任务执行、跨会话记忆检索与 SKILL.md 技能提炼。构建需要 Node.js 24.19.0、PowerShell 5.1 与 Git。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键探测本机五个本地推理引擎端口并接入
- 三区不可变 KV 缓存前缀编译与 Context X-Ray 可视化
- 五重防漏纯本地离线盾：阻断非回环请求、联网搜索与远程 MCP
- 双模型只读竞技场对比 TTFT、生成速率与费用

## 适用场景

- 在本机部署的模型上运行文件读写与命令执行的智能体任务
- 对比本地模型与云端模型的首字延迟、速率与输出差异
- 在无外网环境中锁定数据边界使用智能体

## 场景标签

`AI 助手` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L20: **北辰 Pi 2.0.0（Polaris Next）** 是一款专为 Windows 打造的桌面智能体工作台。它将克制、专注的桌面交互工艺与面向本地部署模型和混合云架构的深度工程控制结合在一起：自动探测本机推理引擎、通过五重防漏
> L27: - **五引擎回环雷达 / 5-Engine Loopback Radar**：一键探测本机回环地址上的 **Ollama** (`:11434`)、**LM Studio** (`:1234`)、**llama.cpp** (`
> L45: - **智能体工作室与实时集群 DAG / Agent Studio & Live Swarm SVG DAG**：在 **智能体** 视图中自定义角色、提示词、模型与工具白名单；任务（Missions）、工作流（Workflow

## 星数曲线

```mermaid
xychart-beta
    title "xuyao-zhang/beichen-pi-desktop 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-11-30 16 → 2026-12-29 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `05102129550b` · [字段定义](../../DATASET.md)*
