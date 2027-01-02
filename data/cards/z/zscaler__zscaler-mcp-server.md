# zscaler/zscaler-mcp-server

⭐ 57 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/zscaler/zscaler-mcp-server) · [官网](https://pypi.org/project/zscaler-mcp/) · 组织维护

**面向 AI agent 的 Zscaler 零信任平台 MCP 管理服务器**

MCP 服务器，将 Zscaler Zero Trust Exchange 平台（ZPA/ZIA/ZDX/ZCC 等）暴露为 402 个工具供 AI agent 调用管理。默认只读模式（110+ list/get 工具），写操作需双重开关加显式白名单启用；工具按 63 个 toolsets 分组可按需加载，list 工具支持 JMESPath 投影；内置输出净化、审计日志、删除操作人机确认等多层安全机制。以 PyPI 包发布，公司团队维护，当前处于公开预览阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 402 个工具覆盖多个 Zscaler 服务，按 63 个 toolsets 分组加载
- 默认只读；写操作需 --enable-write-tools 加 --write-tools 白名单双重启用
- 三阶段输出净化器防御提示注入；删除操作经 MCP elicitation 人机确认
- 所有 list 工具支持 JMESPath 查询参数控制返回字段

## 适用场景

- 用自然语言通过 agent 查询 ZPA 应用段、ZIA 防火墙规则等资源
- 在受控白名单下让 agent 执行 Zscaler 资源的创建/更新/删除
- 按 toolset 裁剪工具面以降低 agent 上下文成本

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L12: **zscaler-mcp-server** is a Model Context Protocol (MCP) server that connects AI agents with the Zscaler Zero Trust
> L34: > **🔒 READ-ONLY BY DEFAULT**: For security, this MCP server operates in **read-only mode** by default. Only `list_*
> L190: 1. **Read-Only Tools Always Enabled**: Safe `list_*` and `get_*` operations are always available (254 tools).

## 星数曲线

```mermaid
xychart-beta
    title "zscaler/zscaler-mcp-server 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-22", "2027-01-02"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-04 56 → 2027-01-02 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `ed34fb5fdea7` · [字段定义](../../DATASET.md)*
