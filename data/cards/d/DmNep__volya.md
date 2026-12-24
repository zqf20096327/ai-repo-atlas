# DmNep/volya

⭐ 3 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/DmNep/volya) · [官网](https://pypi.org/project/volya/) · 个人维护

**Windows 上的极简 LLM agent 运行壳：PowerShell 单工具驱动**

仅用 Python 标准库实现、无第三方依赖的 Windows agent 命令行工具：模型通过一个 powershell 工具在工作目录执行命令，配 reset(summary) 让模型自行重置上下文，每步结果显示 token/费用/耗时计数器。支持 SSE 流式输出、会话持久化与分叉、基于隐藏 git 影子仓库的回合撤销、markdown 技能与自定义斜杠命令。无沙箱、无确认机制，明示不提供 MCP 与插件系统。需 Python 3.11+ 与 Windows PowerShell。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 powershell 工具 + 模型自管理上下文的极简设计
- reset(summary) 与 --autocompact 阈值触发的历史压缩
- 回合撤销：隐藏 git 影子仓库快照恢复文件与历史
- 兼容 Anthropic API 与任意 OpenAI 兼容服务器（本地或云端）

## 适用场景

- 在 Windows 上让 LLM 通过命令行完成编码与运维任务
- 接入本地 OpenAI 兼容服务器运行本地模型 agent
- 用强模型规划、廉价模型执行的子 agent 多智能体编排
- 无沙箱环境下自己掌控全部命令执行的 agent 实验

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: *Volya* (Russian *воля*, "free will") Full freedom, no restrictions: no sandbox, nothing forbidden, no confirmations
> L15: - **Two kinds of backends:** the Anthropic API and any OpenAI-compatible server (Strata, llama.cpp, LM Studio, Olla
> L137: Any server with an OpenAI-compatible API works with `kind = "openai"`, and the Anthropic API with `kind = "anthrop

## 星数曲线

```mermaid
xychart-beta
    title "DmNep/volya 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `3963144bbdc8` · [字段定义](../../DATASET.md)*
