# yonetomo113/memory-doctor

⭐ 3 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/yonetomo113/memory-doctor) · 个人维护 · 中文 README

**维护文件型 AI agent 记忆的 Python CLI 检查工具**

针对以 Markdown 文件存储的 AI agent 记忆（如 MEMORY.md），提供字节预算检查、过期条目识别、将条目移入可验证 detail 文件的溢出方案，以及基于备份与操作日志的恢复。写入默认 dry-run，破坏性操作需审查计划并用 SHA-256 校验与读回验证。仅用 Python 3 标准库，无需外部依赖、API key 或网络。仅在 Linux 上经过验证，不能防止其他进程并发写文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 条目移出主文件后保留可哈希验证的引用与备份恢复
- protected_sections、关键词排除与 allowlist 模式保护关键条目
- 默认 dry-run、fail-closed 设计，操作带日志与锁
- 仅依赖 Python 3 标准库，无外部服务调用

## 适用场景

- 控制 agent 记忆文件超出上下文预算
- 在保留原文的前提下归档 agent 记忆中的旧条目
- 排查溢出引用损坏或中断的移动操作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: Safe maintenance for file-based AI agent memory.
> L5: memory-doctor is a Python CLI for inspecting, organizing, and maintaining file-based AI agent memory.
> L9: The tool uses Python 3's standard library only. It does not require external dependencies, API keys, network access,

## 星数曲线

```mermaid
xychart-beta
    title "yonetomo113/memory-doctor 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `939b982d1e1c` · [字段定义](../../DATASET.md)*
