# ahwurm/localharness

⭐ 93 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/ahwurm/localharness) · [官网](https://localharness.dev) · 个人维护

**本地 LLM 的自托管编码 agent harness：连接自建模型并运行带权限门控的工具代理**

以 Python 包形式安装，通过 OpenAI 兼容 API 连接本地模型（vLLM、llama.cpp、Ollama、LM Studio），或替用户启动模型服务；代理以 YAML 定义，内置读写、bash、python、网页搜索/抓取、MCP 与子代理委派工具，每次工具调用前有权限门控。按模型文件自行推断上下文窗口与启动方式，无原生工具调用的模型提供 XML fallback。记忆、手机页面、Discord、图像生成、浏览器等为可开关插件。会话数据留在本地磁盘，无遥测，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持四种本地运行时（vLLM/llama.cpp/Ollama/LM Studio），统一经 OpenAI 兼容客户端接入
- 每次工具调用前置权限门控，读取不可信内容的代理不获得改动机器的工具
- YAML 定义代理；插件体系覆盖记忆（SQLite）、图像生成（ComfyUI）、手机页面、Discord、无头浏览器
- 可安装 Claude Code 插件布局编写的插件，并有适配报告与限制清单

## 适用场景

- 在自己机器上以本地模型运行编码或研究代理
- 为自建 agent harness 获取事件流、日志与性能数据的基础实现
- 在无遥测、无账户要求下托管本地 LLM 会话

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L7: **The agent harness, metaharness, and runtime for your local models**
> L48: Point it at vLLM, llama.cpp, Ollama or LM Studio; the agents, tools, permission gate and plugins are the same on al

## 星数曲线

```mermaid
xychart-beta
    title "ahwurm/localharness 星数(近 12 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23"]
    y-axis "stars" 76 --> 94
    line [77, 79, 80, 82, 83, 84, 86, 87, 89, 91, 93, 93]
```

2026-11-24 77 → 2026-12-23 93（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7e84dc8815cd` · [字段定义](../../DATASET.md)*
