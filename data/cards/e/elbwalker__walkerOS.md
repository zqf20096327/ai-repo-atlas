# elbwalker/walkerOS

⭐ 360 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/elbwalker/walkerOS) · [官网](https://www.walkeros.io/) · 组织维护

**面向开发者与 agent 的开源代码化标签管理器**

以代码替代传统标签管理器（GTM）的数据采集管道：用一个 JSON flow 文件声明事件来源、处理规则与目标端，支持浏览器与服务端部署、同意（consent）管理与数据路由，运行在自有基础设施上。提供 CLI 的 validate/push/bundle 命令与 TypeScript 包（@walkeros/collector）。AI 部分：通过 MCP 服务器与 Claude Code 插件让 agent 安装配置该管道。旧 GTM 用户可通过 walker.js 渐进迁移。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 JSON flow 文件声明事件采集、映射与投递规则
- CLI 提供 validate/push/bundle 命令，配置可进 git 审查
- MCP 服务器与 Claude Code 插件支持 agent 自动配置
- 服务端可运行于 Express、AWS Lambda 或 GCP Functions

## 适用场景

- 替代云托管标签管理器，自托管采集分析事件
- 在同意（consent）授予前暂存事件，合规路由到 GA4/Meta
- 让 agent 通过 MCP 生成并校验采集配置
- 从 GTM 渐进迁移，先增强 dataLayer 再逐个切换目标端

## 场景标签

 · 领域:数据分析基础设施/标签管理

## 证据(README 行号)

> L20: walkerOS replaces your tag manager with code you own. Collect events, enforce
> L49: In Claude Code, install the walkerOS plugin. It adds the walkerOS MCP servers

## 星数曲线

```mermaid
xychart-beta
    title "elbwalker/walkerOS 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-24"]
    y-axis "stars" 350 --> 361
    line [351, 353, 354, 355, 356, 357, 358, 359, 360, 360]
```

2026-11-25 351 → 2026-12-24 360（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8c197b817f11` · [字段定义](../../DATASET.md)*
