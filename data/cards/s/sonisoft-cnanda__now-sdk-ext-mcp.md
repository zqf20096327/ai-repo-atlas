# sonisoft-cnanda/now-sdk-ext-mcp

⭐ 16 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/sonisoft-cnanda/now-sdk-ext-mcp) · 组织维护

**面向 ServiceNow 实例的 MCP 服务器，供 AI 助手执行脚本与查询**

基于 @modelcontextprotocol/sdk 与 @sonisoft/now-sdk-ext-core 构建的 MCP 服务器，让 Claude Desktop、VS Code、Cursor 等 MCP 客户端对 ServiceNow 实例执行后台脚本、表数据查询、ATF 测试运行、日志跟踪等操作，并提供只读的表行为发现工具（business_rules、flows、ui_actions 等八类配置清点）。支持 OAuth/Basic 别名凭据、headless client credentials、systemd-creds 加密或 file 凭据后端。需要 Node.js >= 26，通过 npx 发布包或源码构建运行，经 stdio JSON-RPC 与 MCP 客户端通信。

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

- 通过 MCP 协议使 AI 助手执行 ServiceNow 后台脚本与表查询
- 表行为发现工具清点 business_rules/workflows/flows 等八类配置
- nex-mcp-auth 凭据管理：OAuth/Basic 别名、headless client credentials、多后端存储
- 提供 readonly/full/developer/flow_developer 等工具包分级

## 适用场景

- 用自然语言让 AI 助手查询 CMDB、sys_user 等表数据
- 在 ServiceNow 实例上远程运行服务端 JavaScript 脚本
- 清点 change_request 等表的自动化配置以规划 ATF 测试覆盖
- 跟踪实例日志与运行 ATF 测试

## 场景标签

 · 领域:企业软件/集成工具

## 证据(README 行号)

> L3: An MCP (Model Context Protocol) server that enables AI assistants to interact directly with ServiceNow instances — e
> L112: The server communicates over **stdio** (standard input/output) using the MCP JSON-RPC protocol. It is not meant to

## 星数曲线

```mermaid
xychart-beta
    title "sonisoft-cnanda/now-sdk-ext-mcp 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-04 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `eb0b56b03074` · [字段定义](../../DATASET.md)*
