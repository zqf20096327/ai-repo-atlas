# yashab-cyber/HackGpt2

⭐ 110 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/yashab-cyber/HackGpt2) · [官网](https://yashab-cyber.github.io/HackGpt2/) · 个人维护

**授权场景下的 AI 安全评估与漏洞管理平台**

面向授权安全评估的漏洞管理平台：Next.js 15 前端仪表盘 + FastAPI 多租户后端（RBAC、TOTP MFA），包含六个专职 agent 覆盖侦察、Web/网络安全评估、漏洞情报（NVD/CISA KEV/CWE/CVSS v3.1）、非破坏性验证与多格式报告（PDF/HTML/JSON/CSV）。安全机制包括工具白名单、人工审批门、SSRF 阻断、提示注入隔离与审计日志；LLM key 未配置时回退到本地确定性引擎。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个专职 agent 覆盖侦察到报告的 9 阶段评估流程
- 工具白名单与人工审批门，AI 输出不直接成为 shell 命令
- 集成 NVD/CISA KEV/MITRE CWE，计算 CVSS v3.1 评分
- PDF/HTML/JSON/CSV 多格式报告输出

## 适用场景

- 为授权的渗透测试项目生成结构化评估报告
- 管理 bug bounty 资产与漏洞修复跟踪
- 在实验环境中执行非破坏性安全验证

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: HackGPT combines a dark-first Next.js security operations dashboard, a multi-tenant FastAPI backend with RBAC and T
> L89: |**AI & Intel**|OpenAI SDK, Anthropic SDK, OpenAI-compatible endpoints (Ollama/vLLM), NIST NVD API 2.0, CISA KEV ca
> L133: When no LLM key is configured, the UI honestly shows **LLM Unconfigured — Local Engine** and executes transparent 

## 星数曲线

```mermaid
xychart-beta
    title "yashab-cyber/HackGpt2 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-12-21 110 → 2026-12-23 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `57019ab98fdd` · [字段定义](../../DATASET.md)*
