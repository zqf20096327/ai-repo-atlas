# evilayman/opencode-raven

⭐ 36 · TypeScript · MIT · 推送 2026-11-20 · [GitHub](https://github.com/evilayman/opencode-raven) · 个人维护

**OpenCode 插件：把嘈杂工具输出代理到子会话，保护主模型上下文**

面向 OpenCode 编码代理的上下文管理插件，将本地搜索与网页/MCP 工具调用委托给独立的 Raven 子代理（raven_seek 与 raven_act 两个委托工具），仅向主会话返回压缩结果。按需加载 MCP schema、预配置 Context7/Exa/Grep.app 端点、统计避免进入主上下文的 token 估算值。支持 OpenCode V2 与 V1 双版本同一包，提供 /raven 命令查看版本、模型、路由与 MCP 健康状态，V2 下支持后台任务与会话续接。限制：无免费模型时搜索路由保持停用，需手动指定模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- raven_seek/raven_act 两个委托工具把工具输出隔离在子会话
- 按需 MCP：schema 不进入主模型工具列表，仅在 Raven Act 内按需加载
- 首次启动自动从 opencode provider 检测可用的零成本工具模型
- 委托后自动批准权限检查（显式 deny 规则仍生效）

## 适用场景

- 网页调研和文档检索时避免大量原始结果涌入主会话
- 接入多个 MCP 服务器但不想让全部 schema 占用主上下文
- 在后台执行检索任务并通过子会话句柄回传结果

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L2:  Keep noisy tool work out of your main OpenCode context.
> L12:  Raven delegates local search to Raven Search and app/tool work to Raven Act, returning compact results to the call
> L16:  Keeps on-demand MCP schemas out of the main model's tool list and loads matching schemas in Raven Act only as need

## 星数曲线

```mermaid
xychart-beta
    title "evilayman/opencode-raven 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-11-08 36 → 2026-12-08 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `f84fe040d55c` · [字段定义](../../DATASET.md)*
