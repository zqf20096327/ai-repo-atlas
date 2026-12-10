# MauroDruwel/NIMStats

⭐ 64 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/MauroDruwel/NIMStats) · [官网](https://nimstats.maurodruwel.be) · 个人维护

**为 NVIDIA NIM 模型提供每小时基准测试与公开仪表盘**

NIMStats 通过 GitHub Actions 定时对 NVIDIA NIM 模型运行基准测试，测量响应时间、吞吐与可用性，结果写入 Cloudflare D1，并由 Cloudflare Pages Functions 驱动的仪表盘读取共享历史。部署方式为 fork 仓库、创建 D1 数据库、配置 Actions 密钥后手动或定时触发工作流；仪表盘含总览、排行榜、模型Explorer、时间线与对比等标签页，并提供 JSON/纯文本的排名 API。测试模型清单存于脚本变量，可本地以 Python 运行单次 profile，数据保留最近 720 次运行。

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

- GitHub Actions 每小时自动对 20+ NIM 模型采集可靠性、延迟与吞吐数据
- Cloudflare D1 存储共享基准历史，Pages Functions 提供只读 API（/api/health、/api/top 等）
- 对比标签页基于失败匹配次数给出备份模型建议
- 支持 code/json/tool 三种本地测试 profile，本地运行不写入共享数据库

## 适用场景

- 持续跟踪多个 NIM 模型的可用性与响应时间变化
- 为业务模型选择提供排行榜与对比数据
- fork 后自建一套模型基准监测仪表盘

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L16: NIMStats runs hourly NVIDIA NIM benchmarks through GitHub Actions and stores the results in Cloudflare D1. The dash
> L55: Select the default branch in **Actions → Benchmark NVIDIA NIM Models → Run workflow**. The preflight job checks the

## 星数曲线

```mermaid
xychart-beta
    title "MauroDruwel/NIMStats 星数(近 10 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10"]
    y-axis "stars" 56 --> 65
    line [58, 57, 58, 60, 61, 63, 64, 63, 64, 64]
```

2026-11-11 58 → 2026-12-10 64（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c0470c8dbe8f` · [字段定义](../../DATASET.md)*
