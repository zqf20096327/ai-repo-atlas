# yonetomo113/musedoctor

⭐ 6 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yonetomo113/musedoctor) · 个人维护 · 中文 README

**维护文件式 AI agent 记忆库的 Python CLI：预算检查与溢出搬迁**

musedoctor 是一个仅依赖 Python 3 标准库的 CLI 工具，用于检查、组织和维护基于文件的 AI agent 记忆。它按可配置的字节预算检查 MEMORY.md 等记忆文件，识别过期条目，生成可审查的溢出搬迁计划，将条目移入带 ID 与 SHA-256 校验的详情文件，并支持备份恢复与完整性修复。写入类命令默认 dry-run，破坏性操作需人工审查计划并加 --yes。工具本身不调用任何 AI 服务，不做语义改写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 字节预算检查与可审查的溢出搬迁计划，计划记录每条目入选理由
- SHA-256 双哈希（原始/规范化）校验与操作日志、备份恢复机制
- protected_sections、排除关键词、keep 标记与 allowlist 模式多级保护
- 仅用 Python 3.9+ 标准库，无需安装依赖、API key 或网络

## 适用场景

- agent 记忆文件超过大小预算时，把细节条目安全搬到详情文件
- 搬迁前后校验引用完整性与条目可恢复性
- 审查搬迁计划，确认关键规则与活跃决策保留在常驻记忆中
- 排查记忆文件中的孤儿块、重复条目与未完成操作

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: musedoctor is a Python CLI for inspecting, organizing, and maintaining file-based AI agent memory.
> L9: The tool uses Python 3's standard library only. It does not require external dependencies, API keys, network access,
> L23: 5. Avoid semantic rewriting. The tool does not summarize, reinterpret, or rewrite memory entries using AI.

## 星数曲线

```mermaid
xychart-beta
    title "yonetomo113/musedoctor 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-21 3 → 2027-01-02 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `271cf89ddb4e` · [字段定义](../../DATASET.md)*
