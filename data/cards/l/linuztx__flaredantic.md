# linuztx/flaredantic

⭐ 37 · Python · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/linuztx/flaredantic) · 个人维护

**给 AI agent 一条命令为本地服务开通公网隧道**

一个 Python CLI 与库，将七种隧道服务（Cloudflare、Pinggy、localhost.run、Serveo、Microsoft Dev Tunnels、Tailscale、bore）统一在 `flare` 命令之后，为本地端口生成公网 URL。针对 agent 使用场景设计：命令立即返回、URL 输出到 stdout、支持 `--json`、退出码与 `--ttl` 自动关闭，登录流程以链接形式分步交付。附带 Agent Skills 格式的技能文件，通过 `npx skills add` 安装到 Claude Code 等代理。同样可供人手与 Python API 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令接入七种隧道服务，其中五种无需账号
- 后台运行、stdout 输出 URL、JSON 输出与明确退出码，适配脚本与 agent 调用
- --ttl 定时关闭，flare list/stop 管理已开隧道
- 自带 Agent Skills 技能文件，支持 Claude Code、Codex、Cursor 等代理安装

## 适用场景

- 让 agent 把本地开发的 web 应用临时公开给手机访问
- 接收需要固定地址的 webhook 回调
- 临时向同事开放本地数据库或 TCP 服务一段时间

## 场景标签

 · 领域:开发工具/网络隧道

## 证据(README 行号)

> L7: Give your AI agent a public URL for anything that runs on your machine.
> L29: Agents build web apps, APIs and webhook handlers on `localhost`, where nobody else can reach them. Tunnel programs 
> L31: Flaredantic puts one command in front of seven tunnel services, and it works the way agents do. It returns as soon 

## 星数曲线

```mermaid
xychart-beta
    title "linuztx/flaredantic 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-31 37 → 2027-01-01 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `1481ace1663f` · [字段定义](../../DATASET.md)*
