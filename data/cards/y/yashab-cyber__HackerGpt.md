# yashab-cyber/HackerGpt

⭐ 110 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/yashab-cyber/HackerGpt) · [官网](https://yashab-cyber.github.io/HackerGpt/) · 个人维护

**为授权安全评估提供 AI 辅助的漏洞管理平台**

面向授权渗透测试与 AppSec 场景的安全评估与漏洞管理平台：Next.js 15 仪表盘 + FastAPI 多租户后端（RBAC、TOTP MFA），运行六个专用 Agent 覆盖侦察、Web/网络评估、漏洞情报、安全验证与报告。工具执行走严格白名单并设人工审批门；集成 NVD、CISA KEV、MITRE CWE 并计算 CVSS v3.1 分数；支持 PDF/HTML/JSON/CSV 报告导出。未配置 LLM key 时切换到本地确定性引擎，强制授权确认与 SSRF/元数据阻断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个专用 Agent 覆盖侦察到报告的 9 阶段评估流程
- 工具白名单执行框架：无任意 shell，活跃步骤需人工审批
- 集成 NVD API 2.0、CISA KEV、MITRE CWE 与 CVSS v3.1 精确评分
- LLM 未配置时展示 Local Engine，执行确定性逻辑

## 适用场景

- 对获授权目标执行自动化安全评估并生成报告
- 管理 bug bounty 项目的漏洞全生命周期
- 在受控实验环境中训练安全评估流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: HackerGPT combines a dark-first Next.js security operations dashboard, a multi-tenant FastAPI backend with RBAC and
> L45: |**Vulnerability Intelligence Agent**|Deduplicates findings by fingerprint, enriches MITRE CWE metadata, calculates

## 星数曲线

```mermaid
xychart-beta
    title "yashab-cyber/HackerGpt 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 109 --> 111
    line [110, 110]
```

2026-12-26 110 → 2026-12-27 110（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f8ae8e3c9dc5` · [字段定义](../../DATASET.md)*
