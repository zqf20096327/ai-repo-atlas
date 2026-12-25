# localstack-ai/locira

⭐ 9 · Rust · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/localstack-ai/locira) · 组织维护

**给 AI agent 提供本地 CPU 运行的认知记忆引擎**

用 Rust 编写的本地认知多模态记忆引擎，100% CPU 运行、默认离线，为任意 AI agent 提供跨会话的持久记忆，覆盖项目、规则、文件与图像。机制上按 7 个脑区组织记忆并做冲突检查，经验需跨 3 个独立会话验证后才写入永久记忆，重复失败被隔离为警告；附带 WebGL/WebXR 3D 大脑查看器（支持 Quest 3）与夜间整理及即时回滚，通过 MCP 与 Claude Code、Cursor 等 agent 自动连接。基准测试声称全部本地运行、无云端 API 调用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 100% CPU 本地运行，默认离线，无需云端 API key
- 7 脑区记忆组织与矛盾记忆冲突检查
- Mastery Gate：3 次跨会话验证后才固化经验，失败隔离为警告
- 3D 大脑查看器，桌面端与 Quest 3 VR/MR 可用

## 适用场景

- 为 AI 编码 agent 提供跨会话的持久项目记忆
- 本地离线环境下管理 agent 的规则、经验与多模态记忆
- 在 3D 视图中观察记忆激活并进行夜间整理回滚

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Local, CPU-only cognitive memory engine with a 3D brain viewer for any AI agent.
> L43: Auto-connect AI coding agents (Claude Code, Codex, Hermes, OpenCode, Cursor, etc.):

## 星数曲线

```mermaid
xychart-beta
    title "localstack-ai/locira 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-25"]
    y-axis "stars" 3 --> 10
    line [4, 9, 9]
```

2026-12-21 4 → 2026-12-25 9（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `be9745845cfe` · [字段定义](../../DATASET.md)*
