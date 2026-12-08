# ferretgeek/prokbot-plus

⭐ 186 · JavaScript · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：用自己选的模型跑 AI 助手**

将 xAI Grok Bot 的服务端以 Docker 容器部署到用户自己的 Linux 服务器，并对官方客户端打补丁使其连接自建服务器。Plus 版新增 Windows/Linux 桌面客户端、自开发 Android App 与网页版；支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，可为每个 Bot 指定主模型、思考强度与备用模型；提供 doctor/init/up/status 部署命令、备份恢复与一份供 AI 执行的部署手册。对话、文件与记忆存于自建服务器，遥测与自动更新关闭；仅限非商业使用，客户端无代码签名。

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

- 支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，每个 Bot 可单独选模型与备用模型
- 多端客户端：Windows/Linux 桌面、自开发 Android App 与浏览器网页版，配对码连接
- 一条命令部署运维（doctor/init/up/status），附带 AI 可照做的部署手册
- Bot 具备跑命令、开浏览器、处理文件、记忆与定时任务能力，执行命令前弹出审批

## 适用场景

- 在自己服务器上运行 Grok Bot 并接入自选的模型服务商
- 在局域网内使用 AI 助手，数据留存本地
- 在 Android 手机或浏览器上访问自托管的 Bot

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L35: ProkBot 把服务端用 Docker 搬到你自己的服务器上，再给官方客户端打补丁，让它连你的服务器。**ProkBot Plus** 在此基础上增加了：
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 25 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 202
    line [9, 12, 20, 38, 49, 52, 64, 70, 87, 101, 115, 131, 146, 149, 152, 153, 158, 161, 165, 167, 175, 179, 180, 185, 185]
```

2026-11-10 9 → 2026-12-08 185（+176）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e17a390ba5c4` · [字段定义](../../DATASET.md)*
