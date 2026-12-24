# icoretech/codex-pooler

⭐ 252 · Elixir · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/icoretech/codex-pooler) · [官网](https://www.codex-pooler.com) · 组织维护

**自托管 Codex 网关：为团队和 agent 管理账号池与稳定 API key**

面向团队与个人的自托管网关，用于运行 Codex 兼容的 agent 与工具：客户端以 Codex 后端或 OpenAI 兼容请求接入，网关按模型支持、配额、健康度与会话连续性选择上游账号，Pool key 在账号增换时保持不变。运营者集中管理 Pool、账号、密钥、路由、请求计费与审计日志，且不存储提示词、文件、音频等会话内容。提供 Docker Compose 与 Kubernetes 部署路径，并给出 20+ 客户端的配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Pool API key 接入多个客户端，上游账号更换时 key 不变
- 基于模型支持、配额与健康度的自动账号选择与路由
- 不存储提示词、回复、文件、图像或音频的用量追踪与排障
- 支持 Docker Compose 与 Kubernetes 部署，带浏览器管理界面

## 适用场景

- 团队共享多个 Codex 上游账号并统一发放 API key
- 为 coding agent 客户端提供稳定的接入端点与配额控制
- 通过仪表盘、邮件或 webhook 监控账号容量与异常

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3:  The full featured self-hosted Codex gateway, for teams, agents and you. Works with:
> L72: Codex Pooler is a self-hosted gateway for running Codex-compatible agents,
> L128: - 🐳 **Run it on your own infrastructure:** start with Docker Compose or deploy

## 星数曲线

```mermaid
xychart-beta
    title "icoretech/codex-pooler 星数(近 9 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-15", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 243 --> 253
    line [244, 245, 246, 247, 248, 249, 250, 252, 252]
```

2026-11-25 244 → 2026-12-24 252（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `30b937924c27` · [字段定义](../../DATASET.md)*
