# dibstern/conduit

⭐ 15 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/dibstern/conduit) · 个人维护

**在手机/桌面浏览器中运行与控制编码 agent 的 Web UI**

Conduit 是一个本地运行的 Node 服务端加 Web UI（PWA），用于在任意设备的浏览器中驱动四个编码 agent（Claude、Codex、Cursor、OpenCode）。通过各 agent 的 SDK 或 app-server 协议发起会话，支持中途转向、排队消息、分支、回退与撤销；会话状态写入每项目一个 SQLite 事件存储，使桌面与手机看到同一份转录、草稿与终端。服务重启可接续进行中的回合。推送通知报告回合完成、失败、提问与权限请求；远程访问依赖 HTTPS（Tailscale Serve 或 mkcert）。需 Node 26.10+，非 OpenCode 专属但主题标签以 opencode 为主。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多设备同一会话：消息、草稿与终端跨桌面/手机连续
- 通过 SDK/协议驱动 Claude、Codex、Cursor、OpenCode 四个 agent，支持多账户与用量提示
- SQLite 事件存储使服务端可重启并接续进行中的回合
- 推送通知覆盖回合完成、失败、提问、权限请求

## 适用场景

- 离开工位后在手机上继续查看和指挥编码 agent
- 为每个 agent 配置 Personal/Work 多账户并查看用量
- 在手机终端上用为拇指设计的键盘操作开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An agentic IDE for Claude, Codex, Cursor and OpenCode, designed for your desk and your phone.
> L51: Conduit drives four agents. You pick one per session in the composer, along
> L199: No. Conduit drives each agent through its SDK or app-server protocol, never by

## 星数曲线

```mermaid
xychart-beta
    title "dibstern/conduit 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-31 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8077bc97aef5` · [字段定义](../../DATASET.md)*
