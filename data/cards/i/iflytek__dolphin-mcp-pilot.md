# iflytek/dolphin-mcp-pilot

⭐ 30 · Python · Apache-2.0 · 推送 2026-11-30 · [GitHub](https://github.com/iflytek/dolphin-mcp-pilot) · 组织维护 · 中文 README

**让 AI agent 通过 MCP 操作 DolphinScheduler 工作流的服务器**

面向 Apache DolphinScheduler 的 MCP server，暴露 59 个工具，覆盖项目、工作流 DAG 创建、调度（cron）、实例控制（暂停/恢复/重跑/从失败点重跑）、资源内容管理、版本回滚/克隆、任务日志查看与原始 API 透传。支持 API Token 与用户名/密码两种鉴权，多租户 HTTP 模式下每个调用方可携带各自凭据。基于 MCP Python SDK 构建，兼容 MCP 2.0 无状态 HTTP 与 1.x 旧客户端；兼容性表仅认证 3.4.2 与 3.2.2 两个后端版本，其余 3.x 需自行验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 59 个工具覆盖 DolphinScheduler 读写运维操作
- 多租户 HTTP 模式，每个调用方使用各自凭据
- MCP 2.0 stateless HTTP，兼容 1.x 旧客户端
- 写操作带超时预算、diff 预览与 expected_version 校验

## 适用场景

- 通过 agent 调查失败的工作流并查看任务日志
- 用自然语言创建 SQL/DAG 工作流并配置调度
- 让 agent 执行数据回填（支持 dry_run 预览）
- 多 agent 共用一个 MCP 服务但各自鉴权访问调度系统

## 场景标签

`工作流自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L12: A production-ready MCP server for Apache DolphinScheduler (小海豚).
> L14: **dolphin-mcp-pilot** exposes **59 tools** for projects, workflows, DAG creation, schedules, instances, resources, 

## 星数曲线

```mermaid
xychart-beta
    title "iflytek/dolphin-mcp-pilot 星数(近 9 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-26", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-16", "2026-12-19", "2026-12-20"]
    y-axis "stars" 24 --> 31
    line [25, 26, 25, 26, 27, 28, 29, 30, 30]
```

2026-11-21 25 → 2026-12-20 30（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e2275c0b0efa` · [字段定义](../../DATASET.md)*
