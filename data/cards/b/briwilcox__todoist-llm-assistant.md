# briwilcox/todoist-llm-assistant

⭐ 21 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/briwilcox/todoist-llm-assistant) · 个人维护

**为 Todoist 任务生成 LLM 可行建议的命令行助手**

读取用户的 Todoist 任务，调用 LLM 为每个任务生成可执行建议并写入任务描述。支持 OpenAI 与 Anthropic 两家模型，可全局、按项目或交互式逐任务切换模型；提供推理力度（reasoning effort）、输出 token 预算、失败回退模型等参数。基于 Python 3.13+ 与 uv 管理，git clone 后运行 bootstrap 脚本安装。使用付费 LLM API，由用户自行承担费用；写入操作可用 --no-update 关闭。与 Todoist 官方无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 OpenAI 与 Anthropic 模型，可全局/按项目/交互式切换
- 推理力度与 token 预算可调，--fallback 自动回退指定模型
- 供应链加固：依赖锁定加哈希、14 天新依赖冷却期、密钥扫描
- 三层测试（单元/SDK 契约/冒烟），无需网络与真实密钥

## 适用场景

- 为积压的 Todoist 任务批量生成下一步行动建议
- 交互式挑选模型处理单个复杂任务
- 在不同项目使用不同的偏好模型

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: An AI assistant for your Todoist tasks. It reads your tasks, asks an LLM for an
> L7: Supports both **OpenAI (GPT-6 family)** and **Anthropic (Claude 5 family)** models,

## 星数曲线

```mermaid
xychart-beta
    title "briwilcox/todoist-llm-assistant 星数(近 2 点)"
    x-axis ["2026-11-24", "2026-12-23"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-24 21 → 2026-12-23 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `e585c288a733` · [字段定义](../../DATASET.md)*
