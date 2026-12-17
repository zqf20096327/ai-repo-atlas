# MiniMax-AI/OpenAgentCore

⭐ 372 · Go · MIT · 推送 2026-12-16 · [GitHub](https://github.com/MiniMax-AI/OpenAgentCore) · [官网](https://openagentcore.dev/) · 组织维护 · 中文 README

**自托管的 Managed Agents 开源实现：长会话运行调用工具的 agent**

用 Go 编写的 agent 运行时基础设施，实现 Managed Agents：一次定义 agent，在长会话中调用工具并在独立沙箱中工作。控制平面、Runner、Dispatcher 为同一二进制的角色，事件持久化到 MySQL，会话可在服务器重启后存活、中断时插入新消息并可回读或流式读取。沙箱支持容器、microVM 或 E2B，空闲时停止但保留 /workspace 文件。提供 Console（英/中）、CLI 与 API 三种访问方式，支持 Feishu/Lark 接入，MIT 许可。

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

- 会话事件持久化到 MySQL，重启后可恢复并可随时流式读取
- 每会话独立沙箱（容器/microVM/E2B），空闲沙箱停止但文件保留
- 兼容 Anthropic Messages 与 OpenAI Chat Completions 端点，含 Ollama 等本地端点
- Console（中英双语）、CLI 与 API 提供同一套操作，按 Space 隔离权限

## 适用场景

- 在自己服务器上自托管长时运行的 agent 会话
- 让 agent 在隔离沙箱中执行命令和编辑文件
- 通过 API 或 CLI 从脚本和其他 agent 调用 agent
- 从飞书/Lark 与 agent 对话

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: An open-source implementation of Managed Agents. Define an agent once, then run it in long sessions that call tools 
> L49: |Control plane|Serves the API and the Console, and writes every event to MySQL|

## 星数曲线

```mermaid
xychart-beta
    title "MiniMax-AI/OpenAgentCore 星数(近 16 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17"]
    y-axis "stars" 326 --> 376
    line [330, 331, 344, 346, 351, 352, 354, 357, 358, 360, 361, 362, 365, 366, 367, 372]
```

2026-11-18 330 → 2026-12-17 372（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `164443855240` · [字段定义](../../DATASET.md)*
