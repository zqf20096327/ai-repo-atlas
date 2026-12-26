# ferretgeek/prokbot-plus

⭐ 207 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端，接自己的模型与多端客户端**

把 xAI Grok Bot 的服务端以 Docker 容器形式搬到用户自己的 Linux 服务器上，并对官方客户端打补丁使其连接自建服务器。Plus 版新增 Windows/Linux 桌面客户端、自开发 Android App 和网页版，支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，可为每个 Bot 指定主模型、思考强度与备用模型。保留原版的工具调用、记忆、定时任务与操作审批；服务器无需显卡，模型走 API。非官方项目，非商业许可证，客户端版本固定需等适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Docker 部署服务端，支持 doctor/init/up/status 一条命令运维
- Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，逐 Bot 配置主/备模型
- 多端客户端：Windows、Linux（x64/ARM64）、Android App、网页版（配对码登录）
- Bot 具备跑命令、开浏览器、处理文件、记忆与定时任务能力

## 适用场景

- 在家庭服务器上自托管 AI 助手，数据不出局域网
- 用自己的 Anthropic 或 OpenAI 模型账号驱动 Grok Bot
- 在手机、平板、电脑多端访问同一个自建 Bot

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L35: ProkBot 把服务端用 Docker 搬到你自己的服务器上，再给官方客户端打补丁，让它连你的服务器。**ProkBot Plus** 在此基础上增加了：
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 148 --> 212
    line [153, 158, 161, 165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 205, 206, 207]
```

2026-11-27 153 → 2026-12-26 207（+54）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `117bce808017` · [字段定义](../../DATASET.md)*
