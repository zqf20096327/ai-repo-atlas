# ferretgeek/prokbot-plus

⭐ 210 · JavaScript · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：个人服务器上跑，模型自选**

对 xAI Grok Bot 的非官方自托管改造：用 Docker 在自己的 Linux 服务器上运行服务端（Host 与 Bot 的 Linux 电脑两个容器），给官方客户端打补丁使其连接自建服务器，并提供自开发的 Android App 与网页版客户端。支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，可按 Bot 指定主模型与备用模型；数据存于自建服务器，遥测与自动更新关闭。采用非商业许可证，客户端需用官方安装包自行生成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，按 Bot 配置主/备模型
- 多客户端支持：Windows/Linux 桌面、自开发 Android App、网页版（配对码登录）
- 一条命令的 doctor/init/up/status 部署工具与备份恢复
- 服务器无需显卡，模型走 API 调用

## 适用场景

- 在家里或个人的 Linux 服务器上运行自己的 AI 助手 Bot
- 用自选的模型接口替代官方云端连接
- 在手机和浏览器上通过配对码访问自建 Bot

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；
> L50: 模型走 API，**服务器不需要显卡**，只运行两个容器：Host 和 Bot 用的 Linux 电脑。

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30"]
    y-axis "stars" 161 --> 214
    line [165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 205, 206, 207, 209, 210]
```

2026-12-01 165 → 2026-12-30 210（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3e90def054a2` · [字段定义](../../DATASET.md)*
