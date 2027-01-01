# openeverest/openeverest

⭐ 1,030 · Go · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/openeverest/openeverest) · [官网](https://openeverest.io/) · 组织维护

**云原生数据库平台：在 Kubernetes 上一键部署管理数据库、存储与 LLM**

面向开发者的开源云原生数据库平台，部署于任意 Kubernetes 集群（云端或本地），目标是加快部署、快速扩缩容、降低数据库管理开销。核心机制：通过 Helm 安装，各技术以 provider 形式在 UI 的 Plugin Hub 中按需安装；提供实例管理、备份自动化、监控优化与安全能力；另附 CLI 管理运行中的实例、备份、用户与设置。v1 已进入维护模式，2027 年底终止支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Helm chart 一条命令安装，provider/Plugin Hub 按需扩展技术栈
- CLI 管理实例、备份、用户与设置（不负责安装升级本体）
- 默认不暴露外部 IP，支持端口转发访问 UI
- 提供商业支持（认证伙伴）与社区支持双通道

## 适用场景

- 在 EKS/GKE 上自助开数据库实例，几 clicks 完成
- 团队自建 DBaaS，降低数据库管理开销
- 在 Kubernetes 上统一供给数据库、存储与 LLM 服务
- 自动化备份与实例监控运维

## 场景标签

 · 领域:云原生基础设施/数据库管理

## 证据(README 行号)

> L20: OpenEverest is an open source cloud-native database platform that helps developers deploy code faster, scale deploy
> L42: OpenEverest is installed with Helm.
> L84:  OpenEverest runs each technology through a provider. Open the **Plugin Hub** in the UI and install the ones you ne

## 星数曲线

```mermaid
xychart-beta
    title "openeverest/openeverest 星数(近 21 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 986 --> 1034
    line [990, 992, 996, 997, 996, 1000, 1002, 1001, 1005, 1006, 1012, 1013, 1015, 1017, 1018, 1022, 1025, 1026, 1027, 1030, 1030]
```

2026-12-03 990 → 2027-01-01 1,030（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `5194e6d4bd53` · [字段定义](../../DATASET.md)*
