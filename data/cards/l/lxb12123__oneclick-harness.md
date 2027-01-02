# lxb12123/oneclick-harness

⭐ 5 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lxb12123/oneclick-harness) · [官网](https://pypi.org/project/oneclick-harness/) · 个人维护 · 中文 README

**Python AI Agent Harness：一行代码运行生产级 agent**

基于 openai/anthropic/google-genai 官方 SDK 构建的模型自适应 Python Agent Harness，提供三级渐进式使用方式：一行启动、scan= 自动发现工具/mcp.json/SKILL.md、完整生产栈。内置定价悬崖上下文控制、prompt cache 断点规划、冻结核心 MCP 发现、4 级 HTTP 400 自愈、字符级流防火墙、多 key 最低价优先故障转移与按 call_id 幂等中断恢复。要求 Python 3.10+，MIT 许可，提供中文文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scan= 一键自动发现 .py 函数、mcp.json 与 SKILL.md 工具
- 基于 models.dev+LiteLLM 实时数据的定价悬崖上下文控制
- 冻结核心顶层 tools 的零缓存破坏 MCP 发现
- 多 key 最低价优先故障转移与预算切片子 agent

## 适用场景

- 一行代码接入官方 SDK 运行生产级 agent
- 给已有工具文件夹快速挂载为 agent 工具集
- 控制长会话 token 成本并保护 KV 前缀缓存命中
- 多 key、多模型环境下做预算与故障转移管理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L24: A model-adaptive, zero-graph-boilerplate Python AI Agent Harness built on official vendor SDKs (`openai`, `anthropi
> L99: OneClick Harness builds on the same clean **control-plane philosophy** popularized by **AWS Strands Agents** (a mod
> L112: |**8. Model Layer, Router & FinOps**|Wraps official `openai`, `anthropic`, and `google-genai` SDKs at `max_retries

## 星数曲线

```mermaid
xychart-beta
    title "lxb12123/oneclick-harness 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-30 5 → 2027-01-02 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6f596fa99a7e` · [字段定义](../../DATASET.md)*
