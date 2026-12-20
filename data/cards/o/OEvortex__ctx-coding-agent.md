# OEvortex/ctx-coding-agent

⭐ 12 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/OEvortex/ctx-coding-agent) · [官网](https://oevortex.github.io/ctx-coding-agent/) · 组织维护

**终端里的极简编程 agent：读码改码跑命令完成多步任务**

Ctx 是一个编程 agent harness：给定目标和工作目录后读取文件、运行命令、编辑代码，自主推进多步任务，无需逐步确认。同一核心提供三种形态：键盘驱动的 Textual TUI、面向脚本与 CI 的 headless CLI、可嵌入的 Python SDK。目录内置 67 个 provider（3 种 API 家族），harness 各子系统均以插件行形式实现，可通过配置替换；会话可恢复、分叉并按快照回退。要求 Python 3.12+，以 ctx-agent 包发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 67 个 provider、3 种 API 家族，可用 YAML 自定义 provider 目录
- 插件组合架构：工具注册、权限门、会话日志等均为可替换行
- 会话可恢复、中途分叉探索不同方案，支持快照回退
- 内置 skill 机制在缺少能力时自行挂载工具或指令目录

## 适用场景

- 在终端通过对话完成加测试、改代码等编码任务
- 在 CI 或脚本中用 headless 模式批量执行一次性任务
- 以 Python SDK 将编程 agent 嵌入自有工作流

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L12: Ctx is a coding agent harness. Give it a goal and a working folder, and it reads files,
> L17: The coding agent is published as `ctx-agent`, built on `ctx-sdk` and `ctx-term`. It
> L62: **67 providers, 3 API families.** The catalog ships 67 providers (61 from `provider.yaml`

## 星数曲线

```mermaid
xychart-beta
    title "OEvortex/ctx-coding-agent 星数(近 3 点)"
    x-axis ["2026-12-12", "2026-12-16", "2026-12-20"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-12 11 → 2026-12-20 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `429cce30ccfd` · [字段定义](../../DATASET.md)*
