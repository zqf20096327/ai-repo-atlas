# QuanBlue/k9w

⭐ 4 · Go · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/QuanBlue/k9w) · [官网](https://k9w.dev/) · 个人维护

**面向运维的浏览器版 k9s 风格 Kubernetes Web UI**

单个静态二进制（Go 后端 + 内嵌 SolidJS 前端）的 Kubernetes Web UI，复刻 k9s 键盘工作流（j/k 移动、/ 过滤、: 命令栏）。功能覆盖集群浏览（含 CRD、日志、YAML、XRay、metrics）、可选写操作（shell、scale、Helm 回滚等）、本地账号与 TOTP/passkey 双因素、按集群 RBAC、审计日志。AI 助手为默认关闭的可选功能，以用户自身权限做只读排查并提议修复。默认只读、无数据库、无遥测，项目处于 v0.1 早期阶段且未经独立安全评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 键盘优先的 k9s 工作流，浏览器中运行
- 默认只读，写操作、shell、Secret 均需 opt-in 且由服务端强制
- 本地用户 + TOTP/passkey 双因素，按集群 RBAC 与审计日志
- 可选 AI 助手，支持 Anthropic、OpenAI 及 OpenAI 兼容端点

## 适用场景

- 在浏览器中用 k9s 风格快捷键浏览和排查集群
- 团队共享集群访问入口，按 RBAC 限制每人权限
- 多集群统一查看与 Helm 版本回滚

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L31: - **Secure by default.** Read-only, shell off, Secret values masked, AI off. Every risky capability is opt-in and e
> L39: - **AI assistant** (opt-in): investigates with your own permissions, cannot write, and proposes fixes that you conf
> L117: |AI assistant|**Off**|`--feature-ai`|

## 星数曲线

```mermaid
xychart-beta
    title "QuanBlue/k9w 星数(近 2 点)"
    x-axis ["2026-12-09", "2026-12-12"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-09 4 → 2026-12-12 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `973c17d4e959` · [字段定义](../../DATASET.md)*
