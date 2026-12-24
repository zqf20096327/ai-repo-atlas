# ferretgeek/prokbot-plus

⭐ 206 · JavaScript · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：用自己的模型跑 AI 助手**

把 xAI Grok Bot 的服务端通过 Docker 部署到自己的 Linux 服务器，并对官方客户端打补丁使其连接自建服务器。Plus 版新增 Windows/Linux/Android/网页版客户端、Anthropic Messages 与 OpenAI Responses/Chat 三种模型接口（每个 Bot 可设主模型与备用模型），修复联网搜索、生图等功能，提供一条命令的部署工具和 AI 可照做的部署手册。非官方项目，仅限非商业使用，需自备支持工具调用的模型接口与 Node.js 环境生成客户端。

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

- Anthropic Messages、OpenAI Responses、OpenAI Chat 三种接口，每个 Bot 可单独选模型和备用模型
- 多客户端支持：Windows、Linux（x64/ARM64）、自开发 Android App 与网页版，配对码连接
- Bot 有自己的 Linux 电脑，能跑命令、开浏览器、处理文件，执行命令前弹确认卡片
- 一条命令的 doctor/init/up/status 部署工具与备份恢复

## 适用场景

- 在局域网或自有服务器上自托管 Grok Bot，数据不出本地
- 给 Bot 换成自己选的 Anthropic 或 OpenAI 兼容模型
- 在 Windows、Android、平板浏览器等多端访问同一个 Bot

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L37: - **更多客户端**：Windows 客户端、Linux 桌面客户端（x64 / ARM64）、自开发的 Android App 和网页版（浏览器打开就能用）；
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 21 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 144 --> 210
    line [149, 152, 153, 158, 161, 165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 205]
```

2026-11-25 149 → 2026-12-24 205（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `4a65dadd35f8` · [字段定义](../../DATASET.md)*
