# Sillyanonymous/ProjectSigma

⭐ 29 · JavaScript · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Sillyanonymous/ProjectSigma) · [官网](https://discord.gg/YpWrpqT4DF) · 个人维护

**自托管的 AI 角色卡库：百万级卡片管理、聊天与浏览**

在本地以小型服务器形式运行的角色卡管理系统，将角色卡、聊天记录、lorebook、persona 与媒体存于一个数据库，通过浏览器从任意设备访问；针对百万级卡片的库设计，提供标签管理、批量操作、前缀搜索与高级筛选。聊天通过用户自己的 OpenAI 兼容端点或 Anthropic API（捆绑扩展）进行，支持流式回复、swipe、分支与提示词管理。扩展引擎与 250+ 个 HTTP API 操作使脚本、Home Assistant、聊天机器人等可作为客户端接入；提供 SillyTavern 库迁移向导。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 面向百万级卡片规模的库：11 种排序、标签合并、去重、批量操作
- 任何 OpenAI 兼容聊天端点可用，Anthropic 经捆绑扩展接入；密钥仅存于服务器
- 250+ 个文档化 HTTP API 操作与扩展引擎，脚本/机器人/Home Assistant 可作客户端
- SillyTavern 用户文件夹整库迁移向导，逐字段校验且源目录只读

## 适用场景

- 把散落的角色卡文件整理成可搜索、可备份的本地库
- 在手机浏览器上与自己的 AI 角色继续桌面上的对话
- 浏览 ChubAI、JanitorAI 等角色站并在应用内导入和同步更新
- 用 API 脚本化批量打标、定时导入导出和库报告

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L4: gallery media in one library on your own machine, lets you search it like a database, chat with your characters thro
> L48: - Your own AI connection. Any endpoint that speaks the OpenAI-compatible chat API, local
> L116: message, lorebook and setting, read and written over plain HTTP, through more than 250 documented operations. If y

## 星数曲线

```mermaid
xychart-beta
    title "Sillyanonymous/ProjectSigma 星数(近 15 点)"
    x-axis ["2026-11-28", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 31
    line [4, 16, 17, 18, 19, 20, 23, 22, 23, 24, 25, 27, 28, 29, 29]
```

2026-11-28 4 → 2027-01-01 29（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `d8de0e54dc55` · [字段定义](../../DATASET.md)*
