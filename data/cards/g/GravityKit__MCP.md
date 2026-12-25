# GravityKit/MCP

⭐ 25 · JavaScript · MIT · 推送 2026-12-18 · [GitHub](https://github.com/GravityKit/MCP) · [官网](https://www.gravitykit.com/mcp/) · 组织维护

**让 AI 客户端通过 MCP 管理 WordPress 表单与条目**

GravityKit 发布的 Model Context Protocol 服务器，将 Gravity Forms 的 REST API 暴露为 26 个静态工具（gf_*），覆盖表单、条目、字段、提交、feed 加载项与通知的增删改查和搜索分页；站点启用 GravityKit Foundation 后还动态生成 gv_*/gb_*/gmig_*/mergetags_* 等产品工具。凭据使用 WordPress 应用密码或 GF API key，经 npx 按需运行，提供 Claude Desktop 一键安装包、Codex CLI 命令及通用配置文件写法；破坏性工具默认禁用，需环境变量显式放行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 26 个静态工具覆盖表单/条目/字段/提交/feed/通知全流程
- GravityKit Foundation 激活时按产品前缀动态生成工具
- 破坏性工具默认禁用，需 GRAVITYKIT_MCP_ALLOW_DESTRUCTIVE 显式命名放行
- 支持应用密码与 GF API key（含只读 key）两种凭据

## 适用场景

- 用 MCP 客户端以自然语言查询和整理表单条目
- 通过对话批量创建/修改表单与字段
- 让 AI 执行完整表单提交流程（含校验）
- 管理 MailChimp/Stripe/PayPal 等 feed 配置

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: A Model Context Protocol (MCP) server for Gravity Forms and GravityKit. Interact with your WordPress forms, feeds, a
> L47:  **Claude Desktop — one click.** Download **gravitykit-mcp.mcpb** and open it. Claude Desktop installs the extensio

## 星数曲线

```mermaid
xychart-beta
    title "GravityKit/MCP 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e675236eb51f` · [字段定义](../../DATASET.md)*
