# ferretgeek/prokbot-plus

⭐ 201 · JavaScript · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：接自己的模型，多端客户端连接**

将 xAI Grok Bot 的服务端以 Docker 容器形式部署到用户自己的 Linux 服务器，并对官方客户端打补丁使其连接自建服务器；界面、工具调用、记忆、定时任务沿用原版。Plus 版增加自研 Windows/Linux 桌面客户端、Android App 与网页版，支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，每个 Bot 可单独指定主模型与备用模型。提供 doctor/init/up 一条命令部署脚本与 AI 可执行的部署手册。需自备支持工具调用的模型 API；非官方，仅限非商业使用。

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

- 服务端 Docker 自托管，对话、文件与记忆存本地服务器
- Anthropic Messages / OpenAI Responses / OpenAI Chat 三种模型接口，可按 Bot 指定主模型与备用模型
- 多端客户端：Windows、Linux（x64/ARM64）、自研 Android App 与网页版，配对码连接
- 一条命令 doctor/init/up/status 的部署与升级工具链

## 适用场景

- 在局域网或自己服务器上运行带电脑操作能力的 AI 助手
- 用自己的模型 API 替代官方云端服务
- 在手机或浏览器上远程查看并接管 Bot 的电脑操作

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 24 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19"]
    y-axis "stars" 91 --> 211
    line [101, 115, 131, 146, 149, 152, 153, 158, 161, 165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 201]
```

2026-11-20 101 → 2026-12-19 201（+100）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `46c6671e42fb` · [字段定义](../../DATASET.md)*
