# berylliumsec/nebula

⭐ 1,202 · Python · BSD-2-Clause · 推送 2026-12-30 · [GitHub](https://github.com/berylliumsec/nebula) · [官网](https://www.berylliumsec.com) · 个人维护

**监督式 AI 安全研究 harness：长时程渗透测试任务管理**

面向安全研究的监督式运行环境：为 Codex、Claude、Grok 或自有模型设定需数天完成的目标，由内置监督者 Butler 跟踪目标、修复停滞任务、在需要时上报决策。项目承载范围、工具、证据、发现与报告，完成任务需引用证据并可经独立评审。代理运行于 Kali 容器、本机或 SSH，不内置攻击 playbook，使用常规安全工具与用户自带的 MCP 服务器和方法论。提供 Linux 桌面应用、浏览器与终端客户端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Butler 监督者可观察、引导或修复停滞目标（Watch/Act 权限分级）
- 支持 20+ provider 类型与账号间故障转移、按阶段路由模型
- 证据引用与独立评审作为完成门槛，报告可签名并导出 PDF
- Docker 模式下限定容器可访问的域名、网络与端口

## 适用场景

- 对自有系统运行数天的漏洞研究任务
- bug bounty 项目中的 web 与 API 评估
- 需要证据链与签名报告的授权渗透测试

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3:  The supervised harness for long-running security research
> L42: - **Your choice of engine.** Use Codex, Claude, and Grok harnesses with several accounts each, or more than 20 prov
> L50: - **Real tools.** Agents work in a hardened Kali container, on your host, or over SSH, with notebooks and a code de

## 星数曲线

```mermaid
xychart-beta
    title "berylliumsec/nebula 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1174 --> 1204
    line [1176, 1177, 1178, 1179, 1180, 1181, 1184, 1187, 1188, 1189, 1191, 1193, 1195, 1198, 1199, 1200, 1201, 1202]
```

2026-12-02 1,176 → 2026-12-31 1,202（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `94dd4aaaa390` · [字段定义](../../DATASET.md)*
