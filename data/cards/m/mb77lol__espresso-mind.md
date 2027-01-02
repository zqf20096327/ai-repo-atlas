# mb77lol/espresso-mind

⭐ 4 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mb77lol/espresso-mind) · [官网](https://mb77lol.github.io/espresso-mind/) · 个人维护

**给 OpenCode V2 代理提供本地持久记忆的插件**

单文件 OpenCode V2 插件，将代理的长期记忆存入本地 SQLite（WAL + FTS5），零运行时依赖，使用 Node 内建模块自动检测 bun:sqlite 或 node:sqlite。检索采用 FTS5 BM25、模糊/三元组匹配与可选仅回环地址的向量，写入经护栏约束（密钥结构化脱敏、模型写入限额、仅主会话写入）。支持英文与阿拉伯语（含埃及方言）归一化与否定感知去重；附带可关闭的装饰性伙伴系统。运行于 Bun 或 Node 22.13+。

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

- 本地单 SQLite 文件存储，无遥测、默认零网络
- FTS5 BM25 + 模糊匹配 + 可选 loopback 向量的分层检索与遗忘曲线
- 结构化密钥脱敏（PEM/JWT/bearer 等形状识别）
- espresso_remember/recall/forget 等工具及 JSON/JSONL 导入

## 适用场景

- 让 OpenCode 代理跨会话记住规则、偏好与项目事实
- 本地隐私优先的记忆管理，数据不出机器
- 排查代理重复失败并形成反身提示
- 沉淀可复用流程为 SKILL.md 技能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A single-file OpenCode V2 plugin that gives your agent durable, searchable, private memory in a
> L20: - **🔒 Local-only** — one SQLite file on your disk. No account, no telemetry, no cloud sync. Even when your LLM is c
> L131: Runs on Bun (`bun:sqlite`) or Node 22.13+ (`node:sqlite`) — auto-detected; anything older refuses to

## 星数曲线

```mermaid
xychart-beta
    title "mb77lol/espresso-mind 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2027-01-01 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `96ab25ea41b7` · [字段定义](../../DATASET.md)*
