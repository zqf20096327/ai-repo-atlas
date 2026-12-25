# activepieces/activepieces

⭐ 26,285 · TypeScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/activepieces/activepieces) · [官网](https://www.activepieces.com) · 组织维护

**开源无代码工作流自动化平台，可把集成发布为 MCP 服务器供 AI agent 使用**

Activepieces 是一个开源工作流自动化平台，提供无代码流程构建器（循环、分支、重试、HTTP、带 NPM 的代码步骤、版本管理、模板），集成以 TypeScript 编写的 piece（npm 包）形式扩展，README 声明有 200+ 集成（另一处写 280+），60% 由社区贡献。AI 相关机制：内置 AI pieces 可配置多种 provider，提供 AI SDK 构建自定义 agent；所有 pieces 可自动暴露为 MCP 服务器，供 LLM 客户端调用。支持自托管与人工审批节点。社区版 MIT 许可，企业功能采用商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 95,357 位贡献者
- 涨星:近 1 天 **+15**(自 20261016 起算)
- 安装:github 包 `release-assets` 月下载无数据
- 平台:— · 协议:MCP

## 能力要点

- 所有 pieces（280+）可自动作为 MCP 服务器供 LLM 客户端使用
- TypeScript piece 框架，npm 包形式发布，支持本地热重载
- 无代码构建器：循环、分支、自动重试、版本化流程
- 人工审批与聊天/表单输入触发器

## 适用场景

- 把内部 SaaS 与服务串联成自动化流程
- 给 AI agent 提供 MCP 工具集
- 搭建需要人工审批环节的业务流程
- 自托管、内网隔离环境下运行自动化

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L39: All-in-one AI automation designed to be **extensible** through a **type-safe** pieces framework written in **TypeSc
> L40: When you contribute pieces to Activepieces they become automatically available as MCP servers that you can use with
> L48: - **🛠️ Largest open source MCP toolkit**: All our pieces (280+) are available as MCP that you can use with LLMs on 

## 星数曲线

```mermaid
xychart-beta
    title "activepieces/activepieces 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 25673 --> 26340
    line [25728, 25745, 25758, 25768, 25787, 25813, 25841, 25857, 25874, 25900, 25923, 25945, 25984, 26017, 26037, 26050, 26077, 26111, 26128, 26157, 26177, 26192, 26214, 26235, 26251, 26267, 26285]
```

2026-11-26 25,728 → 2026-12-25 26,285（+557）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f2573ff7b43a` · [字段定义](../../DATASET.md)*
