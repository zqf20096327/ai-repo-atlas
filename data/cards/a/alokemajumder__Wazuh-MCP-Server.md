# alokemajumder/Wazuh-MCP-Server

⭐ 312 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/alokemajumder/Wazuh-MCP-Server) · [官网](https://wazuhmcp.alokemajumder.com) · 个人维护

**把 Wazuh SIEM 接入 LLM 的 MCP 服务器，供 SOC 安全运营使用**

面向 Wazuh SIEM 的 Model Context Protocol 服务器：通过 stdio 或 Streamable HTTP 向 Claude、Open WebUI 本地模型或自定义 agent 提供 56+ 个工具，覆盖告警分诊、威胁狩猎、漏洞清单、合规视图（PCI DSS/HIPAA/GDPR/NIST/ISO 27001）与主动响应。默认只读、按 token 限定 scope、写操作需确认并审计。支持 Wazuh 4.8–5.0 自动版本检测、输出脱敏、结果完整性提示，提供 Docker Compose、PyPI 与 Kubernetes 部署方式。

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

- 56+ 类型化 MCP 工具，覆盖分诊、狩猎、漏洞、合规与响应
- 12 个命名威胁狩猎、ATT&CK 攻击链排序与信标评分
- 主动响应工具带回滚、验证、受保护目标拒绝与审计日志
- 结果带完整性提示，防止把"查不到"误读为"无异常"

## 适用场景

- SOC 分析师在对话中查询告警时间线与攻击链
- 无外网环境下用 vLLM+Open WebUI 本地模型做威胁狩猎
- 按 CISA KEV/EPSS 证据排序待修补的主机漏洞
- 生成 PCI DSS、ISO 27001 等合规差距分析报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: An open-source Model Context Protocol server for the Wazuh SIEM. It gives Claude, a local model behind Open WebUI, o
> L29: |**A developer building agents**|Connect over stdio or Streamable HTTP and list the tools|77 typed tools with close
> L42: - **Runs the way you work.** `wazuh-mcp-server --stdio` for a desktop client or an editor. HTTP with OAuth and Open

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `f58e063ea314` · [字段定义](../../DATASET.md)*
