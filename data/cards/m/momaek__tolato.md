# momaek/tolato

⭐ 22 · Go · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/momaek/tolato) · 个人维护 · 中文 README

**自托管服务器管理平台：AI agent 经 CLI/技能安全运维服务器集群**

自托管的服务器集群管理平台，由 server（Go/Gin+Postgres+Vue 3 Web UI）、agent（节点上的常驻二进制）和 CLI 组成，提供节点清单、命令执行、文件传输、Web 终端、审计日志、用户/分组权限与 OIDC SSO。AI 接入方式是把一份技能提示粘贴进 Claude Code/Codex 等编码 agent，由 agent 驱动 tolato CLI；服务器端无需配置 LLM。危险命令需确认、可黑名单，全部命令入审计日志。另支持 Prometheus 指标采集、SSH/API key、HTTP API 脚本调用及可选的服务端 Web 聊天。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- skill+CLI 路径：粘贴提示即让编码 agent 操作服务器，无需在服务端配置 LLM
- 危险命令确认/黑名单与全量审计日志
- read-only/read-and-run 授权级别、可撤销密钥、OIDC SSO 与团队分组授权
- 嵌入式 node_exporter 指标经 WebSocket 上送，Prometheus 抓取认证端点

## 适用场景

- 用自然语言查询多台服务器的磁盘、服务状态等指标
- 让 AI agent 推送配置、执行命令并自动等待人工确认高危操作
- 团队按节点分组管理权限并留存命令审计记录
- 用 cloud-init 用户数据让新实例首次启动即加入集群

## 场景标签



## 证据(README 行号)

> L4: Manage your server fleet from the AI agent you already use. Deploy Tolato, put a small agent on each server, paste o
> L6: There is no LLM to configure on the server: the model is whatever already runs your coding agent.
> L25: Under the hood the agent drives the CLI — `tolato nodes list`, `tolato exec web-01 -- …`, `tolato cp ./nginx.conf w

## 星数曲线

```mermaid
xychart-beta
    title "momaek/tolato 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-12-05", "2026-12-24"]
    y-axis "stars" 20 --> 23
    line [21, 22, 22]
```

2026-11-25 21 → 2026-12-24 22（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `94c524c676df` · [字段定义](../../DATASET.md)*
