# Nitjsefnie/claudit

⭐ 18 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Nitjsefnie/claudit) · 个人维护

**自托管 Claude Code 用量仪表盘：成本核算与项目归因**

基于 FastAPI + Postgres + React 的自托管 Web 应用，从 Cloudflare R2 或本地 file:// 镜像摄取会话转录并解析入库，按模型、项目、上下文规模等维度展示成本、token 分布、缓存 TTL 拆分、回复延迟、工具错误率与限流命中等统计。每小时定时摄取，成本在入库时按 pricing.json 预计算，支持跨文件 uuid 去重与 project_aliases 项目别名折叠。明确不做会话质量评分或定性分析，仅提供数字统计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- TTL 正确的成本核算（ephemeral_5m/1h 缓存费率拆分）
- 同时解析 Claude Code JSONL、Codex rollouts 与 Kimi CLI 两种格式
- 从 R2 对象存储摄取以避免本地转录被清理导致历史丢失
- 可配置品牌名，可复用为 codexmeter/kimimeter

## 适用场景

- 统计团队/个人 Claude Code 编码会话的花费与 token 去向
- 按项目归因分析成本与上下文规模的关系
- 监控 API 错误、限流命中与工具错误率随时间的变化

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Claude Code Usage Dashboard** — a self-hosted web app for visualising AI
> L15: claudit **exposes statistics** about Claude Code usage: how much you spent,
> L19: It is deliberately **not** a session-analysis, coaching, or auditing tool. It

## 星数曲线

```mermaid
xychart-beta
    title "Nitjsefnie/claudit 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-29 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `03871c1ac163` · [字段定义](../../DATASET.md)*
