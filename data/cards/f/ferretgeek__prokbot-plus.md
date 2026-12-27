# ferretgeek/prokbot-plus

⭐ 207 · JavaScript · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：自己选模型、数据在自己服务器**

在原 ProkBot 基础上扩展的自托管方案：用 Docker 把 Grok Bot 的服务端搬到用户自己的 Linux 服务器，并对官方客户端打补丁使其连接自建服务器。Plus 版增加 Windows/Linux 桌面客户端、自开发 Android App 和网页版；支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，可按 Bot 配置主模型与备用模型。界面、工具调用、记忆、定时任务与操作审批沿用原版。服务器不需要显卡，模型走 API；仅限非商业使用，与 xAI 无关联。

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

- Anthropic/OpenAI Responses/OpenAI Chat 三种接口，每个 Bot 可单独指定模型和备用模型
- 客户端覆盖 Windows、Linux、macOS、iOS、Android、网页版，配对码连接
- Bot 自带 Linux 电脑，能跑命令、开浏览器、处理文件，执行命令前弹出审批确认
- 一条命令的部署工具（doctor/init/up/status）及 AI 可照做的部署手册

## 适用场景

- 在个人或家庭服务器上运行自己的 AI 助手 Bot，数据不出本地
- 接入自己选的模型服务商替代官方云端
- 在手机、平板或浏览器上远程操控服务器上的 Bot

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L37: - **更多客户端**：Windows 客户端、Linux 桌面客户端（x64 / ARM64）、自开发的 Android App 和网页版（浏览器打开就能用）；
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 21 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 154 --> 211
    line [158, 161, 165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 205, 206, 207, 207]
```

2026-11-28 158 → 2026-12-27 207（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dc3a3befdc3f` · [字段定义](../../DATASET.md)*
