# ferretgeek/prokbot-plus

⭐ 201 · JavaScript · NOASSERTION · 推送 2026-12-17 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端，可自选模型的多端客户端**

把 xAI Grok Bot 的服务端以 Docker 容器形式部署到用户自己的 Linux 服务器，并对官方客户端打补丁使其连接自建服务器；在此上游基础上新增 Windows/Linux 桌面客户端、自开发 Android App 与网页版，支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，可为每个 Bot 指定主模型与备用模型。对话、文件与记忆存储在自建服务器上，遥测与自动更新关闭。要求服务器配置 Docker 与 Compose，模型走 API 无需显卡，仅限非商业使用，客户端版本需等待本项目适配官方新版。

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

- Host 与 Bot 电脑两个 Docker 容器部署，一条命令检查/启动/升级/备份
- 三种模型接口（Anthropic Messages、OpenAI Responses、OpenAI Chat），每 Bot 可选主/备模型
- 多端客户端：Windows/Linux 桌面、自开发 Android App、网页版，配对码登录
- 提供 AI 可照做的部署手册与 doctor/init/up/status 部署工具

## 适用场景

- 在自己的服务器上运行 Grok Bot 并使用自选模型
- 局域网内使用 Bot，数据不出内网
- 在 Windows/Android/浏览器等多端连接自建 Bot 服务

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L35: ProkBot 把服务端用 Docker 搬到你自己的服务器上，再给官方客户端打补丁，让它连你的服务器。**ProkBot Plus** 在此基础上增加了：
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；
> L44: > 非官方项目，与 xAI 无关，仅限非商业使用，见许可与声明。

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 24 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18"]
    y-axis "stars" 76 --> 212
    line [87, 101, 115, 131, 146, 149, 152, 153, 158, 161, 165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201]
```

2026-11-19 87 → 2026-12-18 201（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4904563fe918` · [字段定义](../../DATASET.md)*
