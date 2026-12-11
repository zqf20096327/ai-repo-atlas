# jesseoue/opencode-configs

⭐ 31 · Shell · 推送 2026-11-21 · [GitHub](https://github.com/jesseoue/opencode-configs) · [官网](https://openrouter.ai) · 个人维护

**为 OpenCode 编码代理提供一键部署的配置即代码栈**

面向 OpenCode 1.19.5 的固定版本配置栈，通过 `oc` CLI 安装为 `~/.config/opencode` 活动配置。包含 12 个 markdown 定义的 agent（lead/build/plan/explore 等），分别绑定 GLM、DeepSeek、Venice、Hermes 等模型，分工覆盖编排、实现、只读调研与安全研究。内置 Context7 与 Exa 远程 MCP 服务器，提供 `oc doctor`、`oc validate`、自愈命令与离线校验脚本。需自行配置 OpenRouter/Venice/DeepSeek 等 5 个 API key，无插件依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 12 个 agent 以 markdown 配置定义，绑定指定模型与读写权限
- oc CLI 提供安装、体检、校验与自愈命令
- 内置 Context7 与 Exa 远程 MCP 服务器
- 离线校验与冒烟测试脚本可在不动活动配置的情况下运行

## 适用场景

- 在终端为 OpenCode 快速部署一套多 agent 编码配置
- 按只读/编辑权限分工组织多模型 agent 团队
- 通过校验与自愈命令维护配置栈健康状态

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Pinned, config-as-code stack for OpenCode 1.19.5 with OpenRouter, Venice and DeepSeek. CLI: `oc`. It runs without p
> L38: oc install    # install this stack as the live config

## 星数曲线

```mermaid
xychart-beta
    title "jesseoue/opencode-configs 星数(近 3 点)"
    x-axis ["2026-11-12", "2026-11-15", "2026-12-11"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-11-12 30 → 2026-12-11 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `fe1b75f9125d` · [字段定义](../../DATASET.md)*
