# fischerf/aar

⭐ 40 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/fischerf/aar) · [官网](https://fischerf.github.io/aar/) · 个人维护

**开源命令行编码 Agent：本地运行，接多家模型提供商**

以 Python 实现的编码 Agent，提供 CLI、TUI、Web API 与 ACP（Zed/VSCode 等 IDE）四种运行方式。核心循环精简，消息与工具调用均为类型化事件；工具执行带沙箱、路径限制、命令黑名单与审批门槛；会话保存为 JSONL 可恢复，支持上下文压缩、子代理、token 与成本跟踪。通过 Ollama 本地模型可完全离线运行，不采集遥测数据；未发布到 PyPI，需从 GitHub release 或源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多形态运行：CLI/TUI/HTTP API/ACP 编辑器接入，支持会话中途 /model 切换提供商
- 安全机制：路径限制、命令黑名单、审批门槛、可一次性 WSL Alpine 沙箱隔离
- 子代理系统：嵌套 agent 继承父级沙箱且能力不超父级，max_depth 递减
- 扩展 API：三级自动发现的 Python 扩展，可注册工具、钩子与 slash 命令

## 适用场景

- 在终端或 Zed/VSCode 中让 AI 代理执行编码任务
- 用 Ollama 本地模型在无网络环境下合规使用编码代理
- 在 CI 中以 aar run 一次性执行自动化任务
- 通过扩展系统为代理添加自定义工具与命令

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L28: A lean, provider-agnostic agent framework with a thin core loop, typed event model, sandboxed tool execution, plugg
> L34:  AAR Agent — with CLI/TUI
> L64: |`aar run "…"`|Automation / CI|One-shot task — runs to completion and exits; no interaction|

## 星数曲线

```mermaid
xychart-beta
    title "fischerf/aar 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-22", "2026-12-23"]
    y-axis "stars" 36 --> 41
    line [37, 39, 40]
```

2026-11-24 37 → 2026-12-23 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `83cb6cc5a326` · [字段定义](../../DATASET.md)*
