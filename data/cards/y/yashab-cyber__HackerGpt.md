# yashab-cyber/HackerGpt

⭐ 110 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/yashab-cyber/HackerGpt) · [官网](https://yashab-cyber.github.io/HackerGpt/) · 个人维护

**授权安全评估与漏洞管理平台，AI agent 编排安全工具链**

面向授权渗透测试与 AppSec 防御场景的安全评估平台：Next.js 15 仪表盘 + 多租户 FastAPI 后端（RBAC、TOTP MFA），六个专用 agent 覆盖侦察、Web/网络安全评估、漏洞情报（NVD/CISA KEV/MITRE CWE/CVSS v3.1）、非破坏性验证与报告生成（PDF/HTML/JSON/CSV）。核心机制包括工具白名单执行、授权确认门控、作用域校验与提示注入隔离；未配置 LLM 时降级为本地确定性引擎。支持 Docker Compose 或本地源码部署。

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

- 六个专用 agent：侦察、Web/网络安全评估、漏洞情报、安全验证、报告
- 工具白名单执行框架，AI 输出不直接转为 shell 命令，主动扫描需人工审批
- 漏洞情报集成 NIST NVD API 2.0、CISA KEV、MITRE CWE 与 CVSS v3.1 评分
- 提示注入防御：外部数据隔离在 untrusted 标记内并二次校验

## 适用场景

- 授权范围内的 bug bounty 与安全评估自动化
- AppSec 团队的漏洞管理、去重与修复跟踪
- 生成多格式安全评估报告交付客户或管理层

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L22: HackerGPT combines a dark-first Next.js security operations dashboard, a multi-tenant FastAPI backend with RBAC and
> L45: |**Vulnerability Intelligence Agent**|Deduplicates findings by fingerprint, enriches MITRE CWE metadata, calculates
> L126: |`LLM_PROVIDER`|`openai`, `anthropic`, `openai_compatible`, or `none`|


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e01359bc62e6` · [字段定义](../../DATASET.md)*
