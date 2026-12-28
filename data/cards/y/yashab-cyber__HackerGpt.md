# yashab-cyber/HackerGpt

⭐ 110 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yashab-cyber/HackerGpt) · [官网](https://yashab-cyber.github.io/HackerGpt/) · 个人维护

**授权安全评估与漏洞管理平台，AI 分析发现并出报告**

面向授权渗透测试、AppSec 评审与漏洞管理场景的平台：Next.js 15 仪表盘 + 多租户 FastAPI 后端（RBAC、TOTP MFA），内置六个专项 Agent（侦察、Web/网络安全评估、漏洞情报、安全验证、报告），接入 NVD/CISA KEV/CWE 并计算 CVSS v3.1 评分。关键机制包括工具允许清单与人工审批门、SSRF/元数据拦截、提示注入隔离、非破坏性验证，输出 PDF/HTML/JSON/CSV 报告；未配置 LLM key 时回退到确定性本地引擎。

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

- 六个专项 Agent 覆盖侦察、评估、漏洞情报、验证与报告
- 工具允许清单执行框架：AI 输出不直接成为 shell 命令，主动工具需人工审批
- 漏洞情报集成 NVD API 2.0、CISA KEV、CWE 与 CVSS v3.1 精确评分
- 多格式报告输出（PDF/HTML/JSON/CSV）与修复任务跟踪

## 适用场景

- 对已获书面授权的目标执行分阶段安全评估
- 汇总扫描发现并生成带 CVSS 评分的漏洞报告
- 在 bug bounty 项目中跟踪修复与复测状态

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: ### Authorized AI-Powered Security Assessment & Vulnerability Management Platform
> L22: HackerGPT combines a dark-first Next.js security operations dashboard, a multi-tenant FastAPI backend with RBAC and
> L133: When no LLM key is configured, the UI honestly shows **LLM Unconfigured — Local Engine** and executes transparent 

## 星数曲线

```mermaid
xychart-beta
    title "yashab-cyber/HackerGpt 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-12-26 110 → 2026-12-28 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4e447725c73b` · [字段定义](../../DATASET.md)*
