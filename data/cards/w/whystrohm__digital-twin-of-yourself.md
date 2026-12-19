# whystrohm/digital-twin-of-yourself

⭐ 24 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/whystrohm/digital-twin-of-yourself) · [官网](https://whystrohm.com/twin) · 个人维护 · 中文 README

**个人决策数字孪生：供编码会话查询你的决定与底线**

本地运行的个人数字孪生应用：从一张照片生成 3D 头像、可克隆声音、从笔记与代码仓库读取决策规则，每条决策保存为带来源和日期的 Markdown 文件，新决策可替换旧决策并保留可恢复。它以 MCP server 形式暴露给 Claude Code 等会话工具，提供带出处的问答、逐行语音风格检查（最长 60,000 字符）与受限动作确认；默认设置下数据不出本机，可选功能（Claude 回答、ElevenLabs 声音、fal 头像构建）使用用户自己的 key。不支持原生 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 决策以带来源、理由、日期的 Markdown 笔记保存，可替换与恢复
- MCP server 接口：Claude Code 等会话先查询再行动，会话不能自批提案
- 逐行草稿风格检查（≤60,000 字符）并指出违规词句
- 默认全本地运行，远程功能逐项披露外发内容

## 适用场景

- 让 Claude Code 会话在行动前查询我的决策与限制
- 检查 AI 起草的文案是否符合我的语言风格
- 向孪生提问“我们上个月决定了什么”并获得出处
- 用自己照片和声音构建个人数字分身页面

## 场景标签

`提示工程` `AI 写作` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L1: A digital twin that knows your work. Three inputs go in: your photo becomes the head, your repos are read, your note
> L38: - **Built for agents.** It is an MCP server, so Claude Code can ask it before it guesses and propose a note when yo
> L109: The twin is also an MCP server. Any tool that speaks MCP can ask it before it guesses, and propose a note when you

## 星数曲线

```mermaid
xychart-beta
    title "whystrohm/digital-twin-of-yourself 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-11-29", "2026-12-10", "2026-12-19"]
    y-axis "stars" 22 --> 25
    line [23, 24, 23, 24, 24]
```

2026-11-20 23 → 2026-12-19 24（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `422a210cb233` · [字段定义](../../DATASET.md)*
