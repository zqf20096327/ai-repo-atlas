# sjxx-pixel/AgentOps-Flow

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/sjxx-pixel/AgentOps-Flow) · 个人维护 · 中文 README

**为 LLM 与 Agent 应用提供本地 CI/CD、确定性评测与质量门禁的平台**

面向 LLM/Agent 应用的本地优先 CI/CD 平台：在传统单测之外引入确定性 Agent 评测（版本化 SHA-256 数据集、14 项确定性指标）、五态质量门禁（PASS/FAIL/WARNING/SKIPPED/ERROR，fail-closed）、版本对比、回滚与离线诊断。控制面（FastAPI+Vue3）与执行面（独立 worker 容器）隔离，基于 Docker Compose 与 Jenkins 运行，核心流程无需 GPU 或付费 LLM API；可选 OpenAI 兼容 LLM Judge 与部署 worker。预览版，部分功能（受保护 Judge、盲测 QA）声明为延后。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 确定性 Agent 评测：SHA-256 版本化数据集与 14 项确定性指标，外部 LLM 出口阻断
- 5 态 fail-closed 质量门禁：缺失报告/评估器崩溃归为 ERROR 并阻断发布
- 控制面与执行面隔离：控制面不运行仓库脚本与构建
- 可选 OpenAI 兼容 LLM Judge 与 SSH 多容器 Compose 交付、保卷回滚

## 适用场景

- 为 Agent 应用建立带质量门禁的发布流水线
- 在合入前拦截提示词/检索改动导致的 Agent 回归
- 本地离线运行评测，不依赖付费 LLM API
- 对比不同 Agent 版本的评测指标并控制部署回滚

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Local-first CI/CD, deterministic AI evaluation, quality gating, and controlled delivery for LLM & Agent applicatio
> L27: - **Deterministic, Fail-Closed Quality Gates:** Pass/fail release authority never rests on free-form LLM judgment. 
> L122: - **Deterministic Agent Evaluation & Optional Eval Toggle:** Immutable SHA-256 `JSON`/`JSONL` datasets with extern

## 星数曲线

```mermaid
xychart-beta
    title "sjxx-pixel/AgentOps-Flow 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-20"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-17 5 → 2026-12-20 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `94549c62390d` · [字段定义](../../DATASET.md)*
