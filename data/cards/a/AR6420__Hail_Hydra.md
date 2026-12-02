# AR6420/Hail_Hydra

⭐ 52 · JavaScript · MIT · 推送 2026-11-01 · [GitHub](https://github.com/AR6420/Hail_Hydra) · [官网](https://www.npmjs.com/package/hail-hydra-cc) · 个人维护

**为 AI 编码 CLI 提供多头投机执行的 10 智能体工具包**

面向 Claude Code、Gemini CLI、Codex CLI 与 GitHub Copilot CLI 的多智能体工具包：由一个规范源为各宿主生成原生载荷，给编码 CLI 配置 10 个分工智能体（7 个低价层、3 个中价层），主模型作为编排者负责规划与验证，子任务并行分发到低价层模型执行。机制包括任务级投机执行、哨兵验证扫描、持久化代码库依赖图与基于 CLI 会话日志的真实用量统计。通过 npm 一条命令安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 个智能体按低价/中价两层分工，任务路由到低成本模型
- 哨兵验证：快扫升级深查，主模型对结果复核
- 代码库持久依赖图支持爆炸半径查询
- /hydra:stats 读取 CLI 会话日志报告实际开销与节省

## 适用场景

- 在大规模代码库探索中把文件搜索交给低价层智能体
- 多文件并行修改时按低价/中价层分发子任务
- 新项目构建前做环境与依赖兼容性预检
- 统计编码会话的真实 token 花费与节省

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L19: **Hail Hydra is a free multi-agent toolkit for Claude Code, Gemini CLI, Codex CLI and GitHub Copilot CLI.** It give
> L23: - **Ten heads, two tiers.** Seven cheap-tier heads (Haiku, Flash-Lite, GPT-6 Luna) for search, tests, docs, git and

## 星数曲线

```mermaid
xychart-beta
    title "AR6420/Hail_Hydra 星数(近 6 点)"
    x-axis ["2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-12-02"]
    y-axis "stars" 48 --> 53
    line [49, 50, 49, 51, 52, 52]
```

2026-10-30 49 → 2026-12-02 52（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `2a9e8871621a` · [字段定义](../../DATASET.md)*
