# ferretgeek/prokbot-plus

⭐ 210 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/ferretgeek/prokbot-plus) · 个人维护 · 中文 README

**自托管 Grok Bot 服务端：用自选模型运行 AI 助手**

将 xAI Grok Bot 的服务端以 Docker 容器部署到自己的 Linux 服务器，并通过补丁让官方客户端连接自建服务端。Plus 版增加 Windows/Linux 桌面客户端、自开发 Android App 与网页版；支持 Anthropic Messages、OpenAI Responses、OpenAI Chat 三种模型接口，可按 Bot 指定主模型与备用模型；修复联网搜索、生图等功能；提供 doctor/init/up/status 一条命令部署工具与 AI 可照做的部署手册。仅限非商业许可，依赖支持工具调用的模型 API。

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

- Anthropic/OpenAI Responses/OpenAI Chat 三种接口，每 Bot 可选主模型与备用模型
- 支持 Windows、Linux 桌面、Android App、网页版等多客户端，配对码登录
- 一条命令完成 doctor/init/up/status 部署与升级备份
- 对话、文件、记忆存于自建服务器，遥测与自动更新关闭

## 适用场景

- 在家庭或个人服务器上自托管 Grok Bot 助手
- 用自己的 Anthropic/OpenAI 模型接口替代官方云端
- 在局域网内让手机、电脑、浏览器多端访问同一个 Bot

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L35: ProkBot 把服务端用 Docker 搬到你自己的服务器上，再给官方客户端打补丁，让它连你的服务器。**ProkBot Plus** 在此基础上增加了：
> L38: - **更多模型接口**：Anthropic Messages、OpenAI Responses、OpenAI Chat 三种格式，可以给每个 Bot 指定主模型、思考强度和备用模型；
> L104: 自己动手就照着部署手册做：服务器上 `doctor` → `init` → `up` → `status`，然后在管理页填模型、生成配对码，用客户端连接。

## 星数曲线

```mermaid
xychart-beta
    title "ferretgeek/prokbot-plus 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 172 --> 213
    line [175, 179, 180, 185, 186, 191, 190, 193, 194, 197, 199, 201, 203, 205, 206, 207, 209, 210, 210]
```

2026-12-03 175 → 2027-01-01 210（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `938f93bd2817` · [字段定义](../../DATASET.md)*
