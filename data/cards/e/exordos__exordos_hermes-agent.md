# exordos/exordos_hermes-agent

⭐ 3 · Jinja · 推送 2026-12-09 · [GitHub](https://github.com/exordos/exordos_hermes-agent) · 组织维护

**为 Hermes Agent 提供的 Exordos 元素打包封装仓库**

该仓库是 Hermes Agent（NousResearch 上游项目 v0.23.6）在 Exordos 体系中的 element 封装：仓库本身不含应用源码，只记录固定版本的源码归档地址与 `exordos/elementizer.json` 构建计划，构建时通过 Exordos CLI 拉取上游源码并生成产物。提供本地构建命令（需 SSH 公钥）、基于 Git tag 的版本发布约定，以及 GitHub Actions 共享 CI 工作流（通过 `PUSH_CFG` secret 发布）。面向使用 Exordos CLI 打包和发布 Hermes Agent 的维护者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Hermes Agent v0.23.6，构建时拉取上游归档源码
- exordos/elementizer.json 记录固定源码与构建计划
- 基于 Git tag 的元素版本发布流程
- 提供共享 GitHub Actions CI 工作流

## 适用场景

- 在 Exordos 体系中构建 Hermes Agent 元素产物
- 通过打 tag 发布 Hermes Agent 元素版本

## 场景标签

 · 领域:软件开发/构建与发布基础设施

## 证据(README 行号)

> L3: Exordos element wrapper for Hermes Agent.
> L10: `exordos/elementizer.json`. The repository contains the Exordos wrapping;
> L18: exordos build -i ~/.ssh/id_rsa.pub -f

## 星数曲线

```mermaid
xychart-beta
    title "exordos/exordos_hermes-agent 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `2a18557b51b6` · [字段定义](../../DATASET.md)*
