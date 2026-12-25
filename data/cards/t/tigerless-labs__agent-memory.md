# tigerless-labs/agent-memory

⭐ 2,678 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/tigerless-labs/agent-memory) · 组织维护

**为 AI agent 提供本地长期记忆运行时：Markdown 为源、本地检索**

以 Markdown 文件为唯一事实源、SQLite 索引为可重建缓存，为各类 agent 提供会话间长期记忆。读取路径为本地 BM25（可选向量插件融合），召回返回路径列表而非粘贴文本；写入在会话边界触发蒸馏，另有独立 sleep-time Manage 层做整合与按值遗忘（删除仅以提案确认）。库内无 LLM 客户端，判断借用宿主 agent CLI，无需 API key。需 Python 3.12+ 与 uv，尚未发布到 PyPI，需从源码检出安装。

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

- Markdown 文件为源、索引可 rm 重建且零知识丢失（有测试保障）
- 本地排序召回返回 L0 路径列表，读取路径不调模型不走网络
- sleep-time Manage 层带权威分级，删除仅以提案形式确认
- 通过 mem setup 接入 Claude Code/Codex CLI/Muse Code，同一 store 跨宿主共享

## 适用场景

- 让编码 agent 关闭会话后仍保留学到的项目决策与事实
- 多宿主（Claude Code 与 Codex）共享同一份记忆存储
- 需要可 grep、可 git 化的可迁移 agent 记忆而非黑盒向量库

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L1: ### agent-memory: the long-term memory runtime for AI agents
> L5: An agent that closes its session forgets everything it learned in it. agent-memory is the
> L160: mem setup --host claude-code

## 星数曲线

```mermaid
xychart-beta
    title "tigerless-labs/agent-memory 星数(近 24 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 2514 --> 4484
    line [4320, 3962, 3964, 3966, 3969, 3971, 4050, 4052, 4053, 4049, 4051, 4053, 3731, 3732, 3068, 3069, 3068, 3087, 2948, 2965, 2984, 3001, 3019, 2678]
```

2026-11-26 4,320 → 2026-12-25 2,678（-1,642）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `ebf9e03bd872` · [字段定义](../../DATASET.md)*
