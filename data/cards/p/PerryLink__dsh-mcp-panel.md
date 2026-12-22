# PerryLink/dsh-mcp-panel

⭐ 100 · JavaScript · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 个人维护 · 中文 README

**为 DeepSeek Harness 用户提供 MCP 服务器管理与诊断控制台**

构建在官方 DSH MCP manager/client 之上的社区插件，提供 Web 设置页与 /mcp 命令两类界面：展示各 MCP 服务器的实时连接状态与健康诊断（含自愈建议）、经官方 Settings 执行 config.servers 增删改启停（写入默认关闭、自动备份与回滚）、OAuth 授权管理，以及经官方 ctx.tools.execute() 管线的隔离工具试用台。需宿主 DSH >=0.3.0-rc.4 与 Node >=24.9.0；面板内容与试用结果不进入模型上下文。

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

- /mcp 命令族提供状态摘要、健康诊断、连通性探测与工具试用调用
- config.servers CRUD 走官方 Settings，带 revision 冲突检测与时间戳备份回滚
- 工具试用结果与密钥打码后仅面板可见，不注入模型上下文
- 写入默认关闭，agent 运行时强制走宿主审批链

## 适用场景

- 在 DSH Web GUI 中集中观测 MCP 服务器的连接健康与故障原因
- 通过表单安全地增删改 MCP 服务器配置并管理 OAuth 授权
- 在隔离试用台中调用 MCP 工具而不触发或污染模型上下文

## 场景标签

 · 领域:AI 工具链/MCP 管理基础设施

## 证据(README 行号)

> L22: 官方 `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（旧独立行）是唯一的 MCP 桥接层。`dsh-mcp-panel` 
> L128: - **适用范围**：适合希望在 DSH Web GUI / 命令面集中观测 MCP 连接健康、通过 Settings 安全增删改服务器、管理 OAuth 并隔离试用工具的用户。

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 10 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-22"]
    y-axis "stars" 97 --> 102
    line [98, 99, 100, 101, 100, 101, 100, 101, 100, 100]
```

2026-11-23 98 → 2026-12-22 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `9f37a6fd95fd` · [字段定义](../../DATASET.md)*
