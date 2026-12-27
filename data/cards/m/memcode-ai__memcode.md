# memcode-ai/memcode

⭐ 23 · Go · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/memcode-ai/memcode) · [官网](https://memcode.ai/docs) · 组织维护

**给开发者的带持久仓库记忆的编码 Agent CLI**

单二进制 Go 编写的编码 Agent：终端交互模式 Code 提供任务计划、子代理并行、MCP/Skills/hooks、视觉与 PDF 输入；Agents 模式将同一二进制作为自托管网关，经 Telegram、Slack、Email 等 12 个通道收发消息，并支持带授权哈希、日志与挂起机制的定时自治运行。仓库记忆持久化在 ~/.memcode 与仓库内 .memcode，跨会话保留架构认知与用户偏好。通过 install.sh、go install 或源码构建安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 持久仓库记忆存于 ~/.memcode 与 .memcode，团队共享
- 同一二进制支持终端交互与自托管消息网关（12 通道）
- 自治运行含授权哈希、操作日志、文件访问限定与挂起询问机制
- 可指向自有 API key、本地端点（Ollama）或托管账户

## 适用场景

- 在终端里让 Agent 跨会话延续对仓库的改动与偏好
- 通过 Telegram/Slack 等通道远程给 Agent 派任务
- 让 Agent 定时维护依赖更新、安全通告分诊等常设职责

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3:  The coding agent that remembers your repo.
> L13: One Go binary, two ways to run it. **Code** is the interactive agent in your terminal. **Agents** is the same binar
> L23: Run `memcode` in a repo and you get a full terminal coding agent.

## 星数曲线

```mermaid
xychart-beta
    title "memcode-ai/memcode 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-05", "2026-12-17", "2026-12-20", "2026-12-27"]
    y-axis "stars" 19 --> 24
    line [20, 21, 22, 23, 23]
```

2026-11-28 20 → 2026-12-27 23（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `79c09560ac2c` · [字段定义](../../DATASET.md)*
