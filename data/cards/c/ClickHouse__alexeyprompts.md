# ClickHouse/alexeyprompts

⭐ 30 · HTML · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ClickHouse/alexeyprompts) · [官网](https://clickhouse.com/blog/agentic-coding) · 组织维护

**用 ClickHouse 查看与检索 Claude Code 会话历史的工具**

以 ClickHouse 为后端的会话查看器：从 ~/.claude/projects 读取 Claude Code 的 JSONL 会话并导入 ClickHouse，raw 表使用 JSON 类型提示、物化列与文本索引以加速 UI 查询；提供 upload_incremental.sh 做增量上传（按 path 与 ORDER BY 键去重、幂等、适合 cron），并支持通过 upload_codex.py 将 Codex 会话转换为 Claude Code 形状的行。用户编辑 index.html 填入数据库凭据后打开即可浏览。README 提醒会话导出可能含敏感信息，勿公开分享。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取 Claude Code JSONL 会话导入 ClickHouse，raw 表含物化列与文本索引
- 增量上传脚本支持多机器收集、幂等去重、适合 cron 定时
- upload_codex.py 将 Codex 会话转换为 Claude Code 形状的行（含工具调用、token 用量等）
- index.html 查看器直接查询数据库

## 适用场景

- 汇总多台机器上的 Claude Code 会话并集中检索
- 定时增量上传新会话到 ClickHouse
- 将 Codex 会话导入同一查看器统一浏览

## 场景标签

 · 领域:开发者工具/数据查看

## 证据(README 行号)

> L5: A viewer of Claude Code and Codex sessions with a ClickHouse backend.
> L11: Create the database and tables. The `raw` table uses JSON type hints plus a few

## 星数曲线

```mermaid
xychart-beta
    title "ClickHouse/alexeyprompts 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-29 30 → 2026-12-28 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c399ce427936` · [字段定义](../../DATASET.md)*
