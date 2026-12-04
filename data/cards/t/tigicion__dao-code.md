# tigicion/dao-code

⭐ 788 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/tigicion/dao-code) · [官网](https://www.npmjs.com/package/dao-code) · 个人维护 · 中文 README

**面向中文用户的终端编码 agent，围绕低成本缓存工程构建**

Dao Code（命令 dao）是一个终端原生 AI 编码助手：读取代码、写代码、运行命令并修复 bug，流式输出推理与工具调用，写入/执行经审批门控。针对 DeepSeek V4（1M 上下文）设计，中文优先。核心机制是保持系统前缀/工具表/记忆索引字节稳定以提升 DeepSeek 前缀缓存命中率，配合跨会话 Markdown 记忆文件、自动压缩与会话崩溃恢复（dao -c）。提供 24 个工具、Skills、MCP、Hooks、子代理与多账户配置。安装支持免 Node 的一行脚本、二进制包、npm 与源码构建（Node ≥ 20）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 字节稳定前缀配合 DeepSeek 前缀缓存，/cost 显示命中率与花费
- 跨会话记忆以可编辑的 Markdown 文件存储于 ~/.dao/projects/<repo>/memory/
- 24 工具与边界权限模型，兼容 Claude Code skill 格式，支持 MCP 与 Hooks
- 会话日志崩溃恢复、todo 跨压缩存活、--goal 自主长任务模式

## 适用场景

- 在终端里让 AI 读写代码、跑命令、修 bug 并逐步审批
- 在需要控制 token 成本的前提下长时间自主执行编码任务
- 跨会话保留项目偏好与上下文记忆
- 在无 Claude Code 账户/网络条件下使用编码 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Dao Code (command `dao`) is a terminal-native AI coding assistant: it reads code, writes code, runs commands, and f
> L78: > **Basics (mirror CC, all shipped):** 24 tools · boundary-based permissions (workspace allowed + catastrophic-comm

## 星数曲线

```mermaid
xychart-beta
    title "tigicion/dao-code 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-10", "2026-11-12", "2026-11-23", "2026-12-04"]
    y-axis "stars" 785 --> 789
    line [786, 787, 786, 787, 788, 788]
```

2026-11-01 786 → 2026-12-04 788（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `adcc29f85fd4` · [字段定义](../../DATASET.md)*
