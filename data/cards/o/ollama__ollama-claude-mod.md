# ollama/ollama-claude-mod

⭐ 12 · TypeScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/ollama/ollama-claude-mod) · 组织维护

**在 Claude Code 中接入本地与云端 Ollama 模型的插件**

Claude Code 插件，将本地或远程 Ollama 模型接入 Claude Code 的终端与桌面会话。提供三种路由模式：Full（会话与子代理均用 Ollama 模型）、Subagents（Claude 主持会话、Ollama 模型驱动子代理）、Off（全用 Claude）。提供 /ollama 命令组切换模型与模式，支持上下文长度选择（64K–1M）、每秒 token 显示、模型偏好继承与组织托管设置审批。要求 Claude Code v2.1.326 及以上和已运行的 Ollama 服务。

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

- Full / Subagents / Off 三种模型路由模式
- /ollama 命令组与设置面板管理模型、上下文长度与 Ollama 地址
- 支持本地模型与 Ollama 云端模型，云端模型上下文窗口持久化保存
- 提供企业组织托管设置（managed settings）审批机制

## 适用场景

- 在 Claude Code 终端工作流中使用本地 Ollama 模型驱动子代理
- 为企业环境配置经组织审批的 Ollama 插件
- 在会话与子代理间按需分配不同模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: Use local and cloud Ollama models in Claude Code, in the terminal and Claude Desktop.
> L23: The mod applies your Ollama model and effort when it sends a request to Ollama. Claude Code keeps the model selecte
> L50: Ask Claude to use subagents normally. The plugin applies your selection to native Agent calls.

## 星数曲线

```mermaid
xychart-beta
    title "ollama/ollama-claude-mod 星数(近 3 点)"
    x-axis ["2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12]
```

2026-12-17 10 → 2026-12-20 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `b0d3b372daf0` · [字段定义](../../DATASET.md)*
