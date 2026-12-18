# METR/hawk

⭐ 129 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/METR/hawk) · [官网](https://hawk.metr.org) · 组织维护

**在 AWS 上部署与运行 Inspect AI 评测的云平台**

METR 开发的评测平台，通过 CLI（hawk eval-set）向云端提交 Inspect AI 评测任务，任务以隔离 Kubernetes pod 运行，结果存入 Aurora PostgreSQL 并可经 Web viewer 浏览与检索 transcript。内置 Middleman LLM 代理统一托管多家模型密钥、沙箱默认无网络并可选 gVisor/Kata 加固运行时，提供模型与代码的访问控制。CLI 经 PyPI 安装；自建实例需 AWS 账户、域名、Pulumi、Docker 等。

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

- 一个 YAML 定义 Inspect 任务/agent/模型组合，hawk 运行全部组合
- Middleman LLM 代理托管 Anthropic/OpenAI/Google 等密钥并按各厂商 API 格式转发
- 沙箱默认无互联网，可运行于 gVisor/AWS Nitro/Kata microVM 加固运行时
- Web viewer 实时查看运行状态、搜索 transcript，Scout 扫描器可对 transcript 跑扫描

## 适用场景

- 用 YAML 配置批量运行 AI agent 评测集
- 在云端隔离沙箱中安全运行不可信的 agent 任务
- 对已完成的评测 transcript 做人工基线评测与扫描分析

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Run AI agent evaluations on AWS
> L69: - **Eval sets**: one YAML file names Inspect tasks, agents and models, and Hawk runs every combination.
> L73: - **LLM proxy**: Middleman holds the keys for Anthropic, OpenAI, Google and others, and forwards calls in each prov

## 星数曲线

```mermaid
xychart-beta
    title "METR/hawk 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-26", "2026-11-30", "2026-12-03", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18"]
    y-axis "stars" 118 --> 130
    line [119, 120, 121, 122, 123, 124, 125, 127, 126, 127, 128, 129]
```

2026-11-19 119 → 2026-12-18 129（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `57858f2f50ce` · [字段定义](../../DATASET.md)*
