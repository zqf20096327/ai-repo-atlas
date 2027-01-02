# luispabon/steiner

⭐ 10 · Go · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/luispabon/steiner) · 个人维护

**终端编码 agent：以子 agent 编排方式完成代码工作**

用 Go 编写的终端编码 agent，以单二进制分发并支持自更新。核心机制是子 agent 编排：主 agent 将任务拆解为窄范围子任务，由可异步并行运行的子 agent 处理，再经审查与整合；支持通过模型配置文件为探索、实现、审查环节分配不同层级模型。工具默认在支持的 Linux/Windows 系统上以沙箱运行（文件系统只读、工作区可写）。支持 agent skills（调用时注入）、MCP 服务器、LSP、ACP 编辑器接入与会话恢复/分叉。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 子 agent 异步编排：主 agent 拆解任务，子 agent 并行执行后审查整合
- 模型配置文件按探索/实现/审查分配不同层级模型，可混用订阅与 API
- 可选 advisor 为中小模型提供前沿级推理指导
- 默认沙箱（Linux/Windows）隔离文件系统与环境变量

## 适用场景

- 在终端中通过对话或结构化规划完成代码实现与审查
- 混用订阅与本地/开源模型以控制使用成本
- 将任务无人值守执行并通过 exec 模式集成进其他工具链

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: Steiner is a terminal-based coding agent with a rich TUI. Its main operating principle is built around the concept o
> L13: Works with subscriptions (Codex, OpenCode Go, Claude Code) and regular API access (OpenAI, Anthropic, OpenRouter, L

## 星数曲线

```mermaid
xychart-beta
    title "luispabon/steiner 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6088d57f75b0` · [字段定义](../../DATASET.md)*
