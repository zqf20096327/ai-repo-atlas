# Nitjsefnie/claudit

⭐ 18 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Nitjsefnie/claudit) · 个人维护

**自托管仪表盘：统计 Claude Code 会话成本与用量**

自托管 Web 应用，从 Cloudflare R2 或本地 file:// 镜像摄取会话转录，解析入 Postgres，经 FastAPI 提供 React 前端仪表盘（浏览器内 Babel，无构建步骤）。统计维度包括按模型成本、缓存 TTL 拆分、token 分布、回复延迟、工具错误率、上下文增长、活跃热图、限流命中等；同时解析 Claude Code JSONL、Codex rollouts 与 Kimi CLI 两种格式。定位为仅呈现统计数字，明确排除会话质量分析与 AI 叙事功能，支持多用户认证与只读访客模式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从 R2 持久存储摄取，避免本地转录被清理导致历史统计丢失
- 按缓存 TTL 计费拆分（ephemeral_5m / ephemeral_1h 费率倍数）
- 同一套表解析 Claude Code、Codex、Kimi CLI 三种转录格式
- 配置项可改品牌名，仅凭配置可作 codexmeter / kimimeter 部署

## 适用场景

- 统计个人或团队 Claude Code 的花费与 token 去向
- 长期保存并查看会话用量的历史趋势
- 统一汇总多个 CLI 编码助手（Claude/Codex/Kimi）的用量

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Claude Code Usage Dashboard** — a self-hosted web app for visualising AI
> L15: claudit **exposes statistics** about Claude Code usage: how much you spent,
> L22: already does that. claudit puts the numbers in front of you and stays out of

## 星数曲线

```mermaid
xychart-beta
    title "Nitjsefnie/claudit 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2027-01-02 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `833f68a1ad2e` · [字段定义](../../DATASET.md)*
