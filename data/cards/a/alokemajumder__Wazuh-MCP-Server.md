# alokemajumder/Wazuh-MCP-Server

⭐ 312 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/alokemajumder/Wazuh-MCP-Server) · [官网](https://wazuhmcp.alokemajumder.com) · 个人维护

**给 SOC 团队用自然语言查询 Wazuh SIEM 的 MCP 服务器**

面向 Wazuh SIEM 的 Model Context Protocol 服务器，将 Claude、Open WebUI 后面的本地模型或自建 agent 接入告警分诊、威胁狩猎、漏洞盘点、合规（PCI DSS/HIPAA/GDPR/NIST/ISO 27001）与主动响应工具。默认只读、按 token 限定范围、审计日志；带数据脱敏、结果完整性提示、写操作回滚与确认机制。兼容 Wazuh 4.8–4.14 与 5.0，自动检测版本；提供 stdio 与 Streamable HTTP 两种运行方式。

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

- 56 个工具覆盖告警分诊、威胁狩猎、漏洞、合规与主动响应
- 内部 IP/主机名/用户名以稳定 token 掩码后送入模型
- 主动响应带回滚、验证、范围限制与 confirm 确认机制
- 支持 vLLM + Open WebUI 离线本地模型栈，默认不外呼网络

## 适用场景

- 以对话方式对告警做时间线梳理与 ATT&CK 攻击链追踪
- 离线网络中用本地模型查询 SIEM 数据
- 生成并验证 Sigma 检测规则草案
- 按 CISA KEV/EPSS 排序主机待补丁漏洞

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: An open-source Model Context Protocol server for the Wazuh SIEM. It gives Claude, a local model behind Open WebUI, o
> L29: |**A developer building agents**|Connect over stdio or Streamable HTTP and list the tools|77 typed tools with close
> L41: - **Runs the way you work.** `wazuh-mcp-server --stdio` for a desktop client or an editor. HTTP with OAuth and Open

## 星数曲线

```mermaid
xychart-beta
    title "alokemajumder/Wazuh-MCP-Server 星数(近 8 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-25", "2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 304 --> 313
    line [305, 306, 308, 310, 311, 310, 312, 312]
```

2026-12-20 305 → 2027-01-02 312（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `65d9731a0955` · [字段定义](../../DATASET.md)*
