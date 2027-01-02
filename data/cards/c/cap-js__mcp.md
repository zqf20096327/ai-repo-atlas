# cap-js/mcp

⭐ 22 · JavaScript · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/cap-js/mcp) · 组织维护

**给 SAP CAP 开发者的服务 MCP 协议适配插件**

SAP CAP 生态的插件（protocol adapter），将 CAP 服务通过 Model Context Protocol 暴露给 AI agent 消费。README 不含安装与配置步骤，具体用法指向官方文档；使用时须遵守 SAP API Policy 与相关许可条款，在通过 MCP 端点暴露 SAP 服务或数据前确认合规。项目通过 GitHub issues 接收功能建议与缺陷报告，安全漏洞按安全政策私下披露，版权归 SAP SE 及贡献者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 CAP 服务适配为 MCP 协议端点供 agent 调用
- 以 CAP plugin 形式集成到现有 CAP 应用
- README 声明须遵循 SAP API Policy 与许可条款

## 适用场景

- 把已有 CAP 服务的业务数据与操作暴露给 AI agent
- 在 SAP BTP/CAP 项目中接入 MCP 生态工具链
- 企业内通过统一协议向 agent 开放受治理的服务

## 场景标签

 · 领域:企业应用/MCP 基础设施

## 证据(README 行号)

> L5: This is a protocol adapter for the Model Context Protocol to expose CAP services for agent consumption. For more inf

## 星数曲线

```mermaid
xychart-beta
    title "cap-js/mcp 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-25", "2026-12-30", "2027-01-02"]
    y-axis "stars" 21 --> 24
    line [22, 23, 22, 22]
```

2026-12-04 22 → 2027-01-02 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `0968af019e71` · [字段定义](../../DATASET.md)*
