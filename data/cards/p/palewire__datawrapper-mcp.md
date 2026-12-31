# palewire/datawrapper-mcp

⭐ 66 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/palewire/datawrapper-mcp) · [官网](https://palewi.re/docs/datawrapper-mcp/) · 个人维护

**让 AI 助手通过 MCP 创建 Datawrapper 图表的服务器**

基于 datawrapper Python 库构建的 MCP 服务器与应用，向 AI 助手暴露 8 个工具：列出图表类型、读取配置 schema、创建/更新/发布/删除图表、导出 PNG。支持柱状、折线、面积、散点等 8 类图表，通过 Datawrapper API token 认证，提供托管部署下的 Bearer 头鉴权与自定义指令注入。需 Datawrapper 账号与 MCP 客户端，状态为早期实验性，插件市场安装路径存在已知缺陷。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 8 个 MCP 工具覆盖图表创建、发布、更新、删除与 PNG 导出全流程
- 支持 Claude Desktop/Code、Cursor、VS Code Copilot、ChatGPT 等 8 种客户端
- DATAWRAPPER_MCP_INSTRUCTIONS 环境变量注入自定义图表规范
- 托管部署支持 Authorization 头携带自有 token

## 适用场景

- 在对话中直接生成并发布数据新闻图表
- 将媒体机构图表规范（alt text、命名规则）注入 AI 助手
- 通过聊天批量更新已发布图表的数据与样式

## 场景标签

 · 领域:数据可视化/开发者工具

## 证据(README 行号)

> L5: A Model Context Protocol (MCP) server and app for creating Datawrapper charts using AI assistants. Built on the data
> L32: |Tool|Description|
> L54: - An MCP client such as Claude or OpenAI Codex

## 星数曲线

```mermaid
xychart-beta
    title "palewire/datawrapper-mcp 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-20", "2026-12-23", "2026-12-31"]
    y-axis "stars" 63 --> 67
    line [64, 65, 66, 66]
```

2026-12-02 64 → 2026-12-31 66（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `1b4bbe455dbe` · [字段定义](../../DATASET.md)*
