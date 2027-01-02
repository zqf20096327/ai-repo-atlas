# ferretgeek/prokbot-plus

⭐ 210 · JavaScript · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端，可自选模型并连接多端客户端**

将 xAI 的 Grok Bot 服务端用 Docker 部署到自己的服务器，并对官方客户端打补丁使其连接自建服务。Plus 版新增 Windows/Linux/Android/网页等客户端、Anthropic Messages 与 OpenAI 两种格式共三种模型接口、可按 Bot 配置主模型与备用模型，并修复联网搜索、生图等功能。对话、文件与记忆存储在自建服务器上。仅限非商业使用，客户端需自行从官方安装包生成，无代码签名。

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

- 支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，每个 Bot 可单独指定模型与备用模型
- 提供 Windows、Linux（x64/ARM64）、Android App 与网页版客户端
- 一条命令完成检查、启动、升级、备份，附 AI 可照做的部署手册
- 服务器无需显卡，模型走 API

## 适用场景

- 在自己服务器上运行 Grok Bot 并使用自己选择的模型
- 在 Windows、Android 和浏览器等多端访问自建 Bot
- 让数据留在本地/局域网内，自管备份与用量统计

## 场景标签

`AI 助手` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L33: Grok Bot 是 xAI 的 AI 助手应用。它的 Bot 除了聊天，还有自己的一台 Linux 电脑，能跑命令、开浏览器、处理文件，有记忆和定时任务。原版只能连官方云端。
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 18 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 176 --> 213
    line [179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 205, 206, 207, 209, 210, 210]
```

2026-12-04 179 → 2027-01-02 210（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `364a1332a630` · [字段定义](../../DATASET.md)*
