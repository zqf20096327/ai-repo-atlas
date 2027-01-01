# METR/hawk

⭐ 180 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/METR/hawk) · [官网](https://hawk.metr.org) · 组织维护

**面向 METR 社区：在 AWS 上运行 Inspect AI 评测的平台**

Hawk 是 METR 的评测平台，用于在 AWS 上运行 Inspect AI 评测。用户提供 eval-set YAML，CLI 提交后平台在 EKS 隔离 pod 中运行任务组合，结果写入 Aurora PostgreSQL 与 S3；内置 Middleman LLM 代理托管 Anthropic/OpenAI/Google 等密钥并按各家 API 格式转发，沙箱默认无网络并可运行于 gVisor/Nitro/Kata 加固运行时。使用需 AWS 账户、域名、Pulumi、Docker、Python、Node.js。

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

- YAML 定义 eval-set，枚举 Inspect 任务×agent×模型组合运行
- 沙箱默认无互联网，支持 gVisor / Nitro / Kata 加固运行时
- Middleman 代理统一托管密钥并按各家 API 格式转发
- Web viewer 浏览评测集、搜索转录并实时查看运行状态

## 适用场景

- 部署自有 Hawk 实例运行 agent 评测
- 对任务与模型组合批量运行 Inspect 评测
- 对已完成的评测转录运行 Inspect Scout 扫描

## 场景标签

`模型评测` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Run AI agent evaluations on AWS
> L73: - **LLM proxy**: Middleman holds the keys for Anthropic, OpenAI, Google and others, and forwards calls in each prov

## 星数曲线

```mermaid
xychart-beta
    title "METR/hawk 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 118 --> 185
    line [123, 124, 125, 127, 126, 127, 128, 129, 145, 151, 159, 163, 165, 171, 174, 177, 179, 180, 180]
```

2026-12-03 123 → 2027-01-01 180（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c273300f182a` · [字段定义](../../DATASET.md)*
