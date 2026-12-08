# built-for-devs/quiver

⭐ 35 · TypeScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/built-for-devs/quiver) · [官网](https://quivergtm.dev) · 组织维护

**面向开发者营销团队的版本化营销上下文与 AI 会话工作区**

为开发者营销团队提供的开源工作区：将产品定位、受众、消息与证据以版本化上下文保存，并在此基础上运行 Strategy、Create、Feedback、Analyze、Optimize 等 AI 会话，生成营销内容与投放建议。Web 应用与 MCP 客户端读写同一数据记录，内置 Artemis 技能目录，提供 Content API 发布内容。运行需 Node.js 24、npm 与独立 Supabase 项目，AI 功能需 Anthropic API key；托管版源码与 Tasks 功能不含在本仓库。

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

- 定位/受众/消息/证据的版本化上下文管理，可审阅变更并回滚
- 基于上下文与 Artemis 技能目录组装提示词的 5 类 AI 会话
- 支持 stdio 与 HTTP 两种 MCP 服务端，外部 agent 可读写工作区
- 公共 Content API 供自有站点拉取已发布内容（限流 60 次/分钟/IP）

## 适用场景

- 把产品定位和受众资料存为版本化上下文供 AI 会话复用
- 让 AI 基于团队真实定位起草营销活动与内容
- 通过 MCP 客户端在外部 agent 中读取上下文并回存工作成果

## 场景标签

`AI 写作` `知识库管理` · 领域:内容生成

## 证据(README 行号)

> L3: Quiver is an open-source workspace for developer marketing teams. Keep your product positioning, audience, messaging
> L25: Open localhost:3000/login, choose **Create account**, and use a password of at least 12 characters. Finish onboardi
> L136: Next.js serves the web app, the Content API, and the HTTP MCP endpoint. HTTP and stdio MCP register the same tool 

## 星数曲线

```mermaid
xychart-beta
    title "built-for-devs/quiver 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-08"]
    y-axis "stars" 34 --> 36
    line [35, 35]
```

2026-11-29 35 → 2026-12-08 35（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1159799f0d42` · [字段定义](../../DATASET.md)*
