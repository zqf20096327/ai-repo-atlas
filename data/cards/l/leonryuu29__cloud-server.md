# leonryuu29/cloud-server

⭐ 3 · Python · 推送 2026-11-22 · [GitHub](https://github.com/leonryuu29/cloud-server) · 个人维护 · 中文 README

**在 2核2G 云服务器上自建省 token、能自愈的 QQ AI 助手**

一套部署在低配 Linux 云服务器上的个人 AI 助手方案（角色名「大肥鱼」）：AstrBot 常驻负责 QQ 消息收发与定时任务，DeepSeek 作模型后端，手写 MCP 服务器提供 21 个工具（日报、画廊、网易云、邮件、服务器状态等），另配不用 AI 的看门狗与邮件门铃负责送达检查与自动补发。设计原则是统计与修复全用代码、AI 只在被叫醒时说话，含验收脚本与 9 篇中文文档，README 给出从零复刻的 5 步部署流程，公开版已去除个人密钥与账号信息。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AstrBot + DeepSeek + 手写 MCP 服务器的四角色架构（身体/大脑/手/自主神经）
- 看门狗与邮件门铃不调用 AI，每次运行 0.44 秒、33 MB
- 上下文限 30 轮、电脑端仅加载 7 个工具，DeepSeek 缓存命中 87%
- acceptance.sh 验收脚本覆盖稳定/自动化/送达/自愈等 26 项检查

## 适用场景

- 在低配云服务器上搭一个省 token 的 QQ AI 助手
- 给 QQ 群做定时日报、问候与重要邮件提醒推送
- 通过 QQ 远程派活给电脑端 Claude/Codex 并接收汇报
- 学习 MCP 服务器开发与 systemd/cron 运维实践

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L3: **一台 2 核 2G 的云服务器，从零到一养出一个会自己干活、会自己修自己、还很省 token 的 AI 助手「大肥鱼」。**
> L41: **四个角色：** AstrBot 是身体（收发消息、跑定时任务）· DeepSeek 是大脑 · **dafeiyu-mcp 是手**（AI 主动调用的工具箱）· **看门狗 + 邮件门铃是自主神经**（不用 AI 的后台程序，
> L92: 2. AstrBot 后台接模型（DeepSeek）、人格、QQ 官方机器人

## 星数曲线

```mermaid
xychart-beta
    title "leonryuu29/cloud-server 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-04 3 → 2026-12-06 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f4cd1828e84b` · [字段定义](../../DATASET.md)*
