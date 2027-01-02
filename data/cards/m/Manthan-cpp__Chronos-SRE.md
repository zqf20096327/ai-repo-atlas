# Manthan-cpp/Chronos-SRE

⭐ 12 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/Manthan-cpp/Chronos-SRE) · [官网](https://chronos-sre.vercel.app) · 个人维护

**自主 AI SRE：排查崩溃遥测、沙箱验证修复并提交 PR**

面向 SRE/DevOps/值班工程师的自主故障修复平台：接入任意公开 GitHub 仓库，自动发现 open issue 与失败 CI；用 NVIDIA Nemotron-70B（经 Nebius Token Factory 推理）做根因分析、AST 校验与补丁合成，在隔离沙箱中以 FAIL→EXIT 0 流程确定性验证修复，最终提交带事后证明的 GitHub PR。前端 Next.js、后端 FastAPI，本地部署需 Python 3.11+、Node 18+ 及 Nebius/Tavily/GitHub 三类 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对抗式双 agent（因果推理 + AST 不变式批评）做根因假设与幻觉过滤
- 隔离沙箱确定性验证补丁：复现测试 EXIT 1 → 修复后 EXIT 0
- 验证后自动在隔离分支上提交生产可合并的 GitHub PR
- 接入 OpenTelemetry span 与堆栈遥测，Web UI 展示实时流水线

## 适用场景

- 生产事故的自动根因诊断与修复 PR 生成
- 自动分诊仓库 open issue 与失败的 GitHub Actions CI
- 值班时无需本地搭环境即可复现线上崩溃

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L16: > **Chronos-SRE** is an enterprise-grade autonomous Site Reliability Engineering platform. Powered by **NVIDIA Nemo
> L48: 2. **Causal Reasoning Swarm**: Uses **NVIDIA Nemotron-70B** via **Nebius Token Factory** to isolate root causes and

## 星数曲线

```mermaid
xychart-beta
    title "Manthan-cpp/Chronos-SRE 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2027-01-01 12 → 2027-01-02 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1cd9c6f38e80` · [字段定义](../../DATASET.md)*
