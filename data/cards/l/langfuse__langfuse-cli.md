# langfuse/langfuse-cli

⭐ 71 · TypeScript · MIT · 推送 2026-11-26 · [GitHub](https://github.com/langfuse/langfuse-cli) · [官网](https://langfuse.com/docs/api-and-data-platform/features/cli) · 组织维护

**面向 AI agent 与高级用户的 Langfuse API 命令行工具**

通过命令行调用完整 Langfuse API 的 CLI 工具，支持发现资源（api help）、生成请求体字段 flag、--body-json/--body-file 无损输入、--curl 预览、--json 输出，并定义 0-7 的退出码便于 agent 程序化判断结果。支持 EU/US/Japan/HIPAA 云部署与自托管部署的凭据配置，附带 skills 子命令可安装、更新、推送 Langfuse 托管的技能清单，并可拉取最新 Langfuse skill 注入 agent 上下文。通过 npm 包分发，需项目 API key 认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 全量 Langfuse API 的命令行访问与自然语言式资源发现
- 0-7 退出码设计，便于 AI agent 程序化处理
- skills 子命令支持按名称/标签/版本安装与发布技能
- --body-json/--body-file 提供嵌套对象的无损输入路径

## 适用场景

- 让 AI agent 通过 CLI 直接操作 Langfuse 的 prompts、traces、scores 等资源
- 运维人员批量查询与管理自托管 Langfuse 实例
- 向 agent 的 system prompt 注入最新的 Langfuse 技能文档

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Interact with the Langfuse API from the command line.
> L122: (Useful for agents)

## 星数曲线

```mermaid
xychart-beta
    title "langfuse/langfuse-cli 星数(近 8 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-18", "2026-11-22", "2026-11-29"]
    y-axis "stars" 64 --> 72
    line [65, 66, 65, 68, 69, 70, 71, 71]
```

2026-10-27 65 → 2026-11-29 71（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e76c1d89c6cf` · [字段定义](../../DATASET.md)*
