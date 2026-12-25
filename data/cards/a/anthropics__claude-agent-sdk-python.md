# anthropics/claude-agent-sdk-python

⭐ 8,858 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/anthropics/claude-agent-sdk-python) · 组织维护

**给 Python 开发者的 Claude Agent SDK，接入 Claude Code 构建智能体**

Anthropic 官方的 Python SDK，封装对 Claude Code 的调用：query() 异步函数返回消息流，ClaudeSDKClient 支持双向交互对话，并可用 Python 函数定义自定义工具（进程内 SDK MCP 服务器）与 hooks（在 agent 循环特定点触发确定性处理）。默认捆绑 Claude Code CLI 无需单独安装，也可指定系统安装路径。要求 Python 3.10+，通过 pip 安装，使用受 Anthropic 商业服务条款约束。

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

- query() 异步接口返回 AsyncIterator 消息流
- ClaudeSDKClient 支持双向交互与自定义工具/hooks
- 自定义工具以进程内 SDK MCP 服务器实现，无需子进程
- pip 包自动捆绑 Claude Code CLI，可自定义 cli_path

## 适用场景

- 用 Python 脚本调用 Claude Code 执行文件读写等任务
- 为 agent 注册自定义 Python 工具与生命周期 hooks
- 构建流式交互式 agent 应用

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # Claude Agent SDK for Python
> L3: Python SDK for Claude Agent. See the Claude Agent SDK documentation for more information.
> L75: `ClaudeSDKClient` supports bidirectional, interactive conversations with Claude

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/claude-agent-sdk-python 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 8622 --> 8879
    line [8643, 8650, 8658, 8666, 8670, 8677, 8691, 8699, 8709, 8719, 8726, 8743, 8762, 8772, 8777, 8784, 8787, 8794, 8798, 8815, 8820, 8823, 8829, 8836, 8842, 8850, 8858]
```

2026-11-26 8,643 → 2026-12-25 8,858（+215）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-22 · 置信度 high · 依据 README sha `d18c1252c457` · [字段定义](../../DATASET.md)*
