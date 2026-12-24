# hdhadhiudhw/Slowlight-release

⭐ 3 · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/hdhadhiudhw/Slowlight-release) · 个人维护 · 中文 README

**本地运行的长期记忆个人 Agent，Windows 免安装**

放在用户电脑上的个人 Agent，具备跨会话长期记忆（档案/往事/日记三层）、工具调用（联网搜索读网页、工作区文件读写）、角色卡与技能系统，支持 stdio/HTTP 型 MCP 工具接入。数据全部存于本地 data/ 文件夹，不需注册账号，对话除模型 API 调用外不上传；联网与文件权限默认关闭、逐项授权。模型通过用户自备的 DeepSeek API Key 调用，按用量计费。Windows 10/11 64 位免安装包，仓库只发布程序与文档，不含源码，许可为 PolyForm Noncommercial 1.0.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三层长期记忆（档案/往事/日记），每次对话检索相关记忆带入上下文
- 支持导入 QQ/微信/Telegram 聊天记录与角色卡作为记忆
- stdio 与 HTTP 型 MCP 工具接入，默认停用、逐工具授权
- 本地数据目录、无账号、无云残留，备份与回收站机制

## 适用场景

- 跨会话记住偏好的个人助理/伙伴，做查询、写作、整理、研究
- 导入旧聊天记录，让 Agent 携带过往对话记忆
- 限定在工作区内读写文件的本地文档整理
- 接入 MCP 工具扩展 Agent 能力

## 场景标签

`AI 助手` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **你自己的、长期记得你的个人 Agent（Personal Agent）。**
> L14: 不是"你问一句、它答一句"的聊天机器人，而是一个放在你电脑上的 agent：
> L36: |联网|搜索网页、读网页正文（DeepSeek 官方接口；按次计费）；回答带来源链接|

## 星数曲线

```mermaid
xychart-beta
    title "hdhadhiudhw/Slowlight-release 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `2e429e27ac6a` · [字段定义](../../DATASET.md)*
