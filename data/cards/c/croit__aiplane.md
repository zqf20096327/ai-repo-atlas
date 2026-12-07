# croit/aiplane

⭐ 38 · Rust · AGPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/croit/aiplane) · [官网](https://www.croit.io/solutions/aiplane) · 组织维护

**自托管企业 AI 网关与 agent 平台：接入模型、工具与数据**

面向企业的自托管 AI 基础设施平台，整合员工工作区、多提供商模型网关与业务 agent。网关侧提供 OpenAI 兼容 API 与 Anthropic Messages 格式、多后端池化、健康检查与自动路由、别名、配额与令牌管理；平台侧提供服务器端工具执行、MCP 集成、RAG 知识检索、记忆、浏览器控制扩展、agent 构建器、测试发布流程与审批收件箱；管理侧提供 OIDC 身份、按组权限、ISO 27001/TISAX/TLP 数据分级与 Prometheus 监控。依赖外部 OIDC 身份提供者与 OpenAI 兼容模型服务，自身不含模型服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI 兼容与 Anthropic Messages 双格式网关，多后端池化、健康检查与自动路由
- 服务器端 agent 执行：agent 构建器、测试套件、A2A/网站组件发布、人工审批收件箱
- MCP 与技能集成、Git/WebDAV/Google Drive 知识检索、浏览器控制扩展
- OIDC 身份、按组权限、令牌配额、ISO 27001/TISAX/TLP 数据分级

## 适用场景

- 企业统一接入托管与自托管模型并按成本/质量路由请求
- 为现有应用提供受治理的 OpenAI 兼容 API 与工具调用
- 构建内部业务 agent 并接入公司文档知识库
- 按数据分级与配额管控员工和应用的模型访问

## 场景标签

`模型网关` `RAG` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: ## Your organization's AI workspace, gateway and agent platform.
> L38: - 🔀 **One model gateway across providers.** Connect hosted and self-hosted
> L47: - 🔌 **Familiar APIs for existing clients.** Connect OpenAI-compatible chat,

## 星数曲线

```mermaid
xychart-beta
    title "croit/aiplane 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-16", "2026-11-18", "2026-11-23", "2026-11-28", "2026-12-07"]
    y-axis "stars" 27 --> 39
    line [28, 30, 32, 33, 34, 36, 37, 38, 38]
```

2026-11-07 28 → 2026-12-07 38（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7d07301e74e3` · [字段定义](../../DATASET.md)*
