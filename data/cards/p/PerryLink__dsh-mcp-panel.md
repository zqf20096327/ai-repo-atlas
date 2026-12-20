# PerryLink/dsh-mcp-panel

⭐ 100 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/PerryLink/dsh-mcp-panel) · [官网](https://www.npmjs.com/package/dsh-mcp-panel) · 个人维护 · 中文 README

**DSH 官方 MCP client 的管理控制台：状态、CRUD 与工具试用**

面向 DeepSeek Harness（DSH）用户的 dsh 插件：在 Web GUI 的插件 → MCP 页与 /mcp 命令中提供 MCP 服务器运行时状态视图（transport、连接状态、OAuth、健康诊断）、manager 条目的官方 Settings 写入 CRUD、旧 client 行的可逆 patch 写入（默认关闭、带审批、备份与失败回滚），以及经官方工具管线的工具试用台。传输与协议由官方 manager/client 实现，本插件只操作配置与状态面，不进入模型上下文。安装依赖 dsh 宿主，经 dsh plugin 命令或 DSH 市场添加。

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

- /mcp 命令族：状态、工具、健康诊断、探测、重启与工具试用调用
- Settings 原生 CRUD 写入，含 revision 冲突检测、preview token 与自动备份
- 写入默认关闭，开启后经 owner-only 检查、consent gate、loader 复验与失败回滚
- 插件 UI 覆盖 8 种语言，/mcp 输出支持 en/zh/es/pt/hi

## 适用场景

- 不用手改 YAML 即可增删改 MCP 服务器配置
- 排查 MCP 服务器连接失败原因并按诊断建议处理
- 在调用前试用 MCP 工具并查看 schema 与结果

## 场景标签

 · 领域:AI 开发者工具/MCP 管理

## 证据(README 行号)

> L11: 官方 DeepSeek Harness MCP client 的管理控制台：不用再手改 YAML，在 **插件 → MCP** 里查看实时状态、增删改服务器、管理 OAuth、看健康诊断、试用工具调用。
> L42: 官方 MCP client 是桥接层：每个 MCP 服务器一行 `@deepseek-ai/dsh-mcp-client`（独立行）或官方 manager 的一个 `config.servers` 条目，由它连接传输、同步工具、注
> L158: `@deepseek-ai/dsh-mcp-manager`（0.3 标准 profile）与 `@deepseek-ai/dsh-mcp-client`（独立行/旧 profile）是**唯一的桥接层**：manager 持有

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-mcp-panel 星数(近 12 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-28", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-20"]
    y-axis "stars" 97 --> 102
    line [98, 99, 98, 99, 100, 101, 100, 101, 100, 101, 100, 100]
```

2026-11-21 98 → 2026-12-20 100（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `9b106a5c244f` · [字段定义](../../DATASET.md)*
