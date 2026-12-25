# WaHaiLong/KingdeeMCP

⭐ 174 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/WaHaiLong/KingdeeMCP) · [官网](https://wahailong.github.io/KingdeeMCP/) · 个人维护 · 中文 README

**让 Claude/Cursor 等 AI 助手自然语言操作金蝶云星空 ERP 的 MCP 服务端**

Kingdee MCP Server 是金蝶云星空 ERP 的 MCP 服务端，提供 102 个工具覆盖生产、成本、资产、采购、销售、库存、财务、附件等 17 个业务域，供 Claude、Cursor、Windsurf、Cline 等 MCP 客户端通过自然语言调用金蝶 WebAPI 完成查询与单据写操作。认证采用账号密码（ValidateUser）登录，兼容公有云与私有云，支持 AD 域账号；默认 stdio 运行，可切 SSE/Streamable HTTP 远程部署，提供 Docker 镜像与 compose 配置。注意 0.2.0 起废弃旧 AppID/AppSecret 登录方式；SQL Server 探查工具为可选项，容器内需另装 msodbcsql18 驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 102 个 MCP 工具覆盖采购/销售/库存/财务等 17 大业务域
- 账号密码（ValidateUser）认证，兼容公有云与私有云，支持 AD 域账号
- 支持 stdio/SSE/Streamable HTTP 三种传输模式与 Docker 部署
- 元数据动态查询与本地缓存，基于 FastMCP 框架可扩展自定义工具

## 适用场景

- 业务人员用自然语言自助查询采购订单、库存与财务报表
- 批量提交、审核、下推单据，替代重复手工操作
- 实施阶段快速核查配置数据与客户演示
- 通过微信/WhatsApp/Telegram 经 OpenClaw 操作金蝶 ERP

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: **Kingdee MCP Server** 是金蝶云星空（Kingdee Cloud Star）ERP 的 MCP（Model Context Protocol） 服务端，让 Claude、Cursor、Windsurf、Cli
> L58: - **102 个工具**：覆盖生产、成本、资产、审计、采购、销售、库存、单据附件、财务、委外加工、财务报表等 17 大业务域
> L64: - **安全认证**：采用金蝶官方 WebAPI 认证，账号密码(ValidateUser)登录，兼容公有云和私有云，无第三方应用授权

## 星数曲线

```mermaid
xychart-beta
    title "WaHaiLong/KingdeeMCP 星数(近 21 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 145 --> 176
    line [147, 148, 150, 152, 154, 155, 156, 157, 160, 162, 164, 163, 164, 165, 167, 169, 170, 171, 172, 174, 174]
```

2026-11-26 147 → 2026-12-25 174（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `904ca25af567` · [字段定义](../../DATASET.md)*
