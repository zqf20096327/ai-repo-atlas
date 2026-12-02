# xolo-gateway/xolo

⭐ 10 · Go · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/xolo-gateway/xolo) · [官网](https://xolo-gateway.org/) · 组织维护

**企业级 LLM 网关：认证、代理、配额与用量监控**

面向企业的自托管 LLM 代理网关：通过 OIDC 验证用户身份，代理 OpenAI 兼容的 LLM 请求，按用户实施细粒度配额控制，并提供用量监控与可视化。支持任意环境部署（自托管/本地部署），数据完全自主可控。README 声明项目处于活跃开发阶段，API 处于初期形态，可能不稳定，且随时可能出现修改、更新或弃用；文档位于 docs/ 目录，采用 AGPL-3.0 许可分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- OIDC 用户认证与细粒度用户配额控制
- 代理 OpenAI 兼容的 LLM 请求
- 用量监控与完整可见性
- 自托管/本地部署，数据自主可控

## 适用场景

- 企业内部集中管理员工对 LLM 的访问与用量
- 按用户/团队设置配额并审计 AI 使用情况
- 在自有基础设施上代理 OpenAI 兼容请求

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: - **Authenticate** users via OIDC
> L14: - **Proxy** OpenAI-compatible LLM requests
> L16: - **Monitor** everything, keep full visibility over your AI usage

## 星数曲线

```mermaid
xychart-beta
    title "xolo-gateway/xolo 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-02"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-29 10 → 2026-12-02 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0a95942981a1` · [字段定义](../../DATASET.md)*
