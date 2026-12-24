# mochow13/keen-code

⭐ 92 · Go · MIT · 推送 2026-12-24 · [GitHub](https://github.com/mochow13/keen-code) · [官网](https://mochow13.github.io/keen-code/) · 个人维护

**面向开发者的终端 CLI 编码 agent，按上下文预算管理工具输出**

用 Go 编写、发布为单一二进制的终端编码 agent，MIT 许可。核心机制是跨轮次默认丢弃原始工具输出、保留有界的 TurnMemory 摘要，可通过 /tool-history full 恢复完整保留；MCP 服务器按需加载为 skill 形式以避免 schema 常驻提示词。支持多 provider 自带 API key、12 个内置工具、子代理并行委托、技能系统、持久记忆、会话恢复、上下文压缩与权限守卫。README 另记录其开发流程由编码 agent 在人类指导下以 spec-task-review 循环完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨轮次 TurnMemory 摘要替代原始工具输出，/tool-history 可切换完整保留
- hashline 编辑：read_file 加 N:HASH 锚点，edit_file 原子校验并拒绝过期锚点
- 12 个内置工具 + 技能系统 + 子代理（最多 10 个并行任务委托）
- 可选 Jev 任务分类器按 simple/standard/complex 路由到不同模型

## 适用场景

- 在终端里用自带 API key 进行代码编辑、审查与提交
- 以低 token 成本运行长会话编码任务
- 通过 MCP 接入外部工具并通过技能按需加载 schema
- 配置二级模型对主 agent 输出做对抗性审查

## 场景标签

`编码 Agent` `代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: **Keen Code is the terminal coding agent that treats context as a budget.**
> L46: - **12 built-in tools** — `read_file`, `write_file`, `edit_file`, `memory_write`, `glob`, `grep`, `bash`, `web_fetc

## 星数曲线

```mermaid
xychart-beta
    title "mochow13/keen-code 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-30", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 91 --> 96
    line [93, 94, 95, 94, 95, 94, 93, 92, 92]
```

2026-11-25 93 → 2026-12-24 92（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `fec3d794df3a` · [字段定义](../../DATASET.md)*
