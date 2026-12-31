# alokemajumder/Wazuh-MCP-Server

⭐ 310 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alokemajumder/Wazuh-MCP-Server) · [官网](https://wazuhmcp.alokemajumder.com) · 个人维护

**连接 Claude/LLM 与 Wazuh SIEM 的 MCP 服务器**

面向 Wazuh SIEM 的 Model Context Protocol 服务器，提供 56–76 个类型化工具，覆盖告警分诊、威胁狩猎、漏洞清单、合规视图（PCI DSS/HIPAA/GDPR/NIST/ISO 27001/SOX）与主动响应动作。支持 Claude、Open WebUI 背后的本地模型及任意 MCP 客户端，经 stdio 或 Streamable HTTP 接入；默认只读、按 token 限权、审计日志，写操作需 wazuh:write 作用域并要求确认。支持 Wazuh 4.8–4.14 与 5.0，提供 Docker Compose、GHCR 镜像、PyPI 与 Kubernetes 清单部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 56–76 个类型化工具覆盖分诊、狩猎、漏洞、合规与响应
- 读默认只读，写操作带回滚/验证工具、confirm 门槛与审计日志
- 内置掩码选项，内部 IP/主机名以稳定 token 送达模型
- 提供 vLLM + Open WebUI 本地模型栈，默认无外呼

## 适用场景

- 让 SOC 分析师用自然语言查询告警时间线与攻击链
- 离网环境用本地模型查询 SIEM 数据
- 按 CISA KEV/EPSS 证据排序补丁优先级
- 从告警起草并验证 Sigma 检测规则

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: An open-source Model Context Protocol server for the Wazuh SIEM. It gives Claude, a local model behind Open WebUI, o
> L41: - **Runs the way you work.** `wazuh-mcp-server --stdio` for a desktop client or an editor. HTTP with OAuth and Open

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/Wazuh-MCP-Server 星数(近 7 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 304 --> 312
    line [305, 306, 308, 310, 311, 310, 310]
```

2026-12-20 305 → 2026-12-31 310（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `4495358ad0d8` · [字段定义](../../DATASET.md)*
