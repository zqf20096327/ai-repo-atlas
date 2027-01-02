# DDNdles/Better-DeepSeek-Harness

⭐ 17 · TypeScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/DDNdles/Better-DeepSeek-Harness) · 个人维护 · 中文 README

**DeepSeek Harness 用户的一站式 21 插件合集包**

面向 DeepSeek Harness（DSH）的 All-in-One 插件合集，将 21 个独立 dsh-* 插件收拢进 pnpm Monorepo，构建为零运行时依赖的 .tgz 离线安装包。提供设置页内的原生总控管理页，支持按模块即时热启停、Cordis 子 Fiber 故障隔离、旧版独立插件冲突自动避让。模块覆盖模型中心与本地反代、双模型编排、多 Agent 工作流、会话归档/导入/分享、Token 用量统计与磁盘清理等；通过 npm 或 GitHub dist 分支安装，兼容 CLI、Web 与 Desktop 客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 dsh-* 插件聚合为单个零运行时依赖 .tgz 包，支持热启停
- Cordis 子 Fiber 故障隔离：单模块错误不影响宿主与其余模块
- 模型中心支持 11 本地反代、双模型编排与多 Agent 动态工作流
- 每小时自动巡检上游 21 个仓库并 git subtree 增量同步发版

## 适用场景

- 为 DSH 客户端统一安装与管理 21 个功能模块
- 在 DSH 中接入本地模型反代并做双模型编排
- 统计 Token 用量、TPS/TTFT 并分析清理磁盘占用
- 从独立 dsh-* 插件零数据丢失迁移到合集包

## 场景标签

`多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L30: 面向 **DeepSeek Harness (DSH)** 的**一站式全家桶插件合集（All-in-One Plugin Suite）**。将 21 个独立开源的 `dsh-*` 插件收拢到单一 `pnpm` Monorepo（
> L55: |DSH DeepSeek Harness|`>= 0.3.0-rc.1 < 0.5.0`|同时兼容 CLI、Web 与 Desktop 客户端|

## 星数曲线

```mermaid
xychart-beta
    title "DDNdles/Better-DeepSeek-Harness 星数(近 10 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 18
    line [3, 5, 9, 10, 11, 12, 14, 16, 17, 17]
```

2026-12-16 3 → 2027-01-02 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7a4620fd821a` · [字段定义](../../DATASET.md)*
