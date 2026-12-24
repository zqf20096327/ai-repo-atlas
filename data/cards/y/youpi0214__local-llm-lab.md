# youpi0214/local-llm-lab

⭐ 59 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/youpi0214/local-llm-lab) · 个人维护

**指导 agent 搭建并维护本地 LLM 基础设施的工具包**

一个以 agent 引导为方式的工具包，覆盖从硬件探测、模型与推理引擎对比、客户端接入验证到基准测试和更新维护的本地 LLM 部署流程。核心是 Python CLI（python3 -B -m lab 系列），提供 simulate 模式可在无 GPU 下生成模拟推荐报告；也支持让 Codex CLI、Claude Code、OpenCode 等 agent 读取仓库提示词自动完成安装。基准测试提供 Quick/Standard/Comprehensive 分级模式，大模式需预留 GPU。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 硬件探测与模型/引擎匹配的离线模拟推荐（low-vram、cpu-only 等示例 profile）
- lab.choose、lab.rehearse、lab.update 等子命令覆盖选型、演练、更新回滚
- 分级基准测试（Quick/Standard/Comprehensive）生成私有 Markdown/HTML 报告
- 探测与规划本地运行，不向 provider 发送数据

## 适用场景

- 在自有硬件上选型并部署本地聊天/编程模型
- 让编码 agent 按提示词自动完成本地 AI 环境搭建
- 对本地部署的模型配置做基准对比并留存报告
- 管理已有本地安装的更新与回滚

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: Local LLM Lab helps you check hardware, compare models and inference engines,
> L22: ## Start with your own agent
> L24: Use Codex CLI, Claude Code, OpenCode or a local agent that can inspect and

## 星数曲线

```mermaid
xychart-beta
    title "youpi0214/local-llm-lab 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 37 --> 61
    line [39, 59]
```

2026-12-23 39 → 2026-12-24 59（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9f074042785f` · [字段定义](../../DATASET.md)*
