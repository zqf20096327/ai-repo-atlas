# AnelMusic/harness-engineering-0-1

⭐ 10 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/AnelMusic/harness-engineering-0-1) · 个人维护

**从单次 LLM 调用到编码 agent 的渐进式教程脚本集**

由 14 个递进式 Python 脚本组成的 harness engineering 教程：每个脚本在前一版基础上新增一项能力（工具注册、agent 循环、shell 工具、计划模式、todo、上下文压缩、skills、子代理、hooks、后台任务、精准编辑），每章记录改动动机与遗留问题。默认通过 Ollama 本地运行 Qwen4，无需 API key；任意 OpenAI 兼容 API 亦可配置。章节 15、16 尚未完成。第 5 章起依赖 bash，Windows 需 WSL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 14 个可独立运行的递进式脚本，每个新增一项 agent 能力
- 覆盖 agent 循环、上下文压缩、子代理、hooks 等机制
- 默认本地 Ollama + Qwen4 运行，无需 API key
- 支持任意 OpenAI 兼容 API 通过 .env 切换

## 适用场景

- 想理解 agent 循环与上下文管理如何从零搭建
- 学习 coding agent 的工具调度与计划模式实现
- 在本地复现并故意打破每个脚本以观察 agent 失效方式

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L21: The guide is a chain of small Python scripts, fourteen so far. Each script is the previous one plus a single new ab
> L62: All scripts need Python 3.10 or newer, the OpenAI client and `python-dotenv`. By default they talk to Qwen4 running

## 星数曲线

```mermaid
xychart-beta
    title "AnelMusic/harness-engineering-0-1 星数(近 5 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 2 --> 11
    line [3, 5, 6, 10, 10]
```

2026-12-25 3 → 2027-01-01 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `e01771fa9d84` · [字段定义](../../DATASET.md)*
