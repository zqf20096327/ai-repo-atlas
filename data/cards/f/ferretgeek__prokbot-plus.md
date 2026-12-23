# ferretgeek/prokbot-plus

⭐ 203 · JavaScript · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：用自己选的模型跑 Bot**

将 xAI Grok Bot 的服务端通过 Docker 迁移到自己的服务器，并对官方客户端打补丁使其连接自建服务器；Plus 版增加 Windows/Linux/Android/网页版客户端、三种模型接口（Anthropic Messages、OpenAI Responses、OpenAI Chat）以及联网搜索、生图等修复功能和一条命令的部署工具。界面、工具调用、记忆与定时任务沿用原版。需自备支持工具调用的模型 API，仅限非商业使用，客户端版本固定需等适配。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Anthropic / OpenAI Responses / OpenAI Chat 三种模型接口，每个 Bot 可单独配置主模型与备用模型
- 多客户端支持：Windows/Linux 桌面、自开发 Android App 与网页版（配对码登录）
- 一条命令完成检查、启动、升级、备份，附带 AI 可照做的部署手册
- 对话、文件和记忆存于自建服务器，遥测与自动更新关闭

## 适用场景

- 不想让 Grok Bot 数据存在官方云端，改为存自己服务器
- 用 Anthropic 或 OpenAI 兼容模型替代官方云端驱动 Bot
- 在手机和平板浏览器上访问自己的 Bot 服务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L35: ProkBot 把服务端用 Docker 搬到你自己的服务器上，再给官方客户端打补丁，让它连你的服务器。**ProkBot Plus** 在此基础上增加了：
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 141 --> 208
    line [146, 149, 152, 153, 158, 161, 165, 167, 175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 203]
```

2026-11-24 146 → 2026-12-23 203（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bbd0c33bbf15` · [字段定义](../../DATASET.md)*
