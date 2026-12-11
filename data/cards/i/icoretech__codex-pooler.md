# icoretech/codex-pooler

⭐ 248 · Elixir · NOASSERTION · 推送 2026-12-10 · [GitHub](https://github.com/icoretech/codex-pooler) · [官网](https://www.codex-pooler.com) · 组织维护

**自托管 Codex 网关：为团队聚合多账号 Codex 访问**

Codex Pooler 是一个自托管网关，供团队与 agent 通过稳定的 Pool API key 访问 Codex 兼容服务。客户端发送 Codex 后端或 OpenAI 兼容请求，网关根据模型支持、配额、会话连续性与健康状态选择上游账号，上游账号增减时 Pool key 保持不变。运维侧提供 Pool/账号/API key 管理、请求计费、审计日志、告警与个人用量面板；声明不存储 prompt、文件、音频或原始凭据。支持 Docker Compose 与 Kubernetes 部署。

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

- 稳定 Pool API key，替换上游 Codex 账号无需改客户端配置
- 基于模型支持、配额与健康的自动账号选择路由
- 覆盖 Codex CLI/Desktop、OpenCode、OpenClaw、Hermes、Pi、OMP、OMO、Cursor 等多种客户端接入配置
- 声明不存储 prompt、回复、文件、音频、图片或原始凭据

## 适用场景

- 团队共享多个 Codex 账号并提供统一的 API key 访问入口
- 为多个编码 agent 与 IDE 插件统一配置上游接入
- 按 key 设置请求限额与每日/每周用量配额

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L72: Codex Pooler is a self-hosted gateway for running Codex-compatible agents,
> L78: Clients send familiar Codex backend or OpenAI-compatible requests; Codex Pooler

## 星数曲线

```mermaid
xychart-beta
    title "icoretech/codex-pooler 星数(近 10 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-19", "2026-11-21", "2026-11-27", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-11"]
    y-axis "stars" 239 --> 249
    line [240, 242, 243, 245, 244, 245, 246, 247, 248, 248]
```

2026-11-12 240 → 2026-12-11 248（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `66d428a37709` · [字段定义](../../DATASET.md)*
