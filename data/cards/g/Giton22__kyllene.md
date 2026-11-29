# Giton22/kyllene

⭐ 394 · Kotlin · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Giton22/kyllene) · [官网](https://kyllene.app) · 个人维护

**自托管 Hermes Agent 的原生 Android 客户端：手机上对话、审批与跟进**

Kyllene 是一个独立开发的原生 Android 客户端，连接用户已在服务器、家庭实验室、VPS 或 Tailscale 上运行的 Hermes Agent dashboard 网关，应用本身无服务器、无账号。功能覆盖：流式回复与 Markdown/TeX/代码高亮渲染、发送中插话与排队、文件与图片收发、设备端或网关听写与语音通话；审批与 sudo 提示、子代理与后台进程查看、定时任务、技能/MCP 服务器开关、Hermes 配置编辑；会话侧栏组织、成本与 token 统计、离线加密副本、 Wear OS 与 Pebble 手表支持。要求 Hermes Agent 0.22.0+，通过 APK 分发，另有实验性桌面应用。项目由志愿者维护、MIT 许可、不含 Nous Research 官方背书。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接自托管 hermes dashboard 网关，无服务器、无账号、无分析追踪
- 审批/提问/sudo 通知内联处理，子代理、后台进程与检查点可视化管理
- 支持定时任务、机器人与房间、技能/工具集/MCP 服务器开关及配置编辑
- Wear OS 与 Pebble 手表应用、可选端到端加密推送（ntfy，无需 Google 服务）

## 适用场景

- 在手机上与自托管 Hermes Agent 对话并审批其命令执行
- 通过通知远程跟进 agent 的子代理、后台进程与定时任务
- 管理多台网关与机器人，查看成本、token 与上下文用量

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L20: Kyllene connects to the `hermes dashboard` you already run on a server, homelab, VPS or Tailnet, the
> L21: same way Hermes Desktop's "Remote gateway" connection does. There is no Kyllene server and no account:
> L127: |**Hermes Agent**|Hermes Agent 0.22.0 or newer (tested to 0.23.4), with the dashboard running (`hermes dashboard`)

## 星数曲线

```mermaid
xychart-beta
    title "Giton22/kyllene 星数(近 21 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 192 --> 412
    line [210, 215, 224, 264, 271, 275, 281, 282, 287, 289, 293, 300, 301, 305, 307, 308, 314, 331, 345, 352, 394]
```

2026-10-31 210 → 2026-11-29 394（+184）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1eb137b054f3` · [字段定义](../../DATASET.md)*
