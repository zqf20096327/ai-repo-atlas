# cheaper-inference/reduce-ai-costs

⭐ 102 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/cheaper-inference/reduce-ai-costs) · [官网](https://www.cheaperinference.com) · 组织维护

**本地扫描代码库 LLM 调用并估算切换到 Cheaper Inference 的省钱 CLI**

提供免费 CLI 与 agent 技能两种形态：本地扫描 JavaScript/TypeScript/Python 代码中的 OpenAI 与 Anthropic SDK 调用，下载公开价目表，计算切换到 Cheaper Inference 路由后的月度节省估算，并生成可回滚的代码变更预览。审计不需要账号或 API key，源码与用量数据留在本地；可用计费导出（CSV/JSON/JSONL）或内置 recorder 记录真实 token 用量以提升覆盖率。切换采取改 base URL 与 key 的方式，保留原 SDK，支持环境变量一键回滚。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地扫描 OpenAI/Anthropic SDK 调用并下载公开价目表做成本对比
- 内置 recorder 记录真实 token 用量，支持 CSV/JSON/JSONL 计费导入
- save 命令按预估节省排序并生成 diff 预览，默认不做任何修改与线上调用
- 可安装为 codex/claude/cursor/openclaw 等 coding agent 的技能

## 适用场景

- 审计项目里哪些模型调用可以省 token 或换更便宜的路由
- 用计费导出生成带逐路由切换开关的本地 HTML 报告
- 在正式投入前用 $1 基准额度测试模型的成本与延迟

## 场景标签

 · 领域:LLM 基础设施/成本审计

## 证据(README 行号)

> L3: Find the OpenAI and Anthropic calls that would cost less through Cheaper Inference. Keep your models and SDKs. See t
> L36: The first run finds SDKs and model calls in JavaScript, TypeScript and Python, checks endpoints and features, and l

## 星数曲线

```mermaid
xychart-beta
    title "cheaper-inference/reduce-ai-costs 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 3 --> 111
    line [12, 23, 48, 63, 102]
```

2026-12-27 12 → 2027-01-01 102（+90）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f1c4bb48228f` · [字段定义](../../DATASET.md)*
