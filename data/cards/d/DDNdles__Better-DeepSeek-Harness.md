# DDNdles/Better-DeepSeek-Harness

⭐ 16 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/DDNdles/Better-DeepSeek-Harness) · 个人维护 · 中文 README

**面向 DeepSeek Harness 用户的 21 插件一站式合集包**

面向 DeepSeek Harness (DSH) 的插件合集，将 21 个独立 dsh-* 插件收拢进单一 pnpm Monorepo 并构建为单个零运行时依赖的 .tgz 离线包。功能分组覆盖模型中心与本地反代、双模型编排、多 Agent 工作流、侧栏对话、会话导入分享、用量统计与磁盘清理。提供按模块热启停、Cordis 子 Fiber 故障隔离、旧版独立插件冲突避让与「设置 → Better DSH」原生总控页。要求 DSH 0.3.x 配 @next 通道、DSH 0.2.x 配 latest 通道，Node.js ≥ 24。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 21 个 dsh-* 模块聚合为单个 .tgz 离线安装包，零运行时依赖
- 按模块即时热启停与 Cordis 子 Fiber 故障隔离
- 旧版独立 dsh-* 插件自动冲突探测与避让
- CI 每小时自动 git subtree 同步 21 个上游仓库并发版

## 适用场景

- 一站式管理 DSH 的全部插件模块并按需启停
- 从独立插件零数据丢失迁移到合集包
- 统计 Token 用量并分析 DSH 磁盘占用

## 场景标签

`编码 Agent` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L30: 面向 **DeepSeek Harness (DSH)** 的**一站式全家桶插件合集（All-in-One Plugin Suite）**。将 21 个独立开源的 `dsh-*` 插件收拢到单一 `pnpm` Monorepo（
> L55: |DSH DeepSeek Harness|`>= 0.3.0-rc.1 < 0.4.0`|同时兼容 CLI、Web 与 Desktop 客户端|

## 星数曲线

```mermaid
xychart-beta
    title "DDNdles/Better-DeepSeek-Harness 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 17
    line [3, 5, 9, 10, 11, 12, 14, 16, 16]
```

2026-12-16 3 → 2026-12-28 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `26f298a259c7` · [字段定义](../../DATASET.md)*
