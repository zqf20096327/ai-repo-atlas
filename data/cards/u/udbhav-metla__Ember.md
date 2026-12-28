# udbhav-metla/Ember

⭐ 3 · Python · 推送 2026-12-25 · [GitHub](https://github.com/udbhav-metla/Ember) · [官网](https://ember-inky-five.vercel.app) · 个人维护

**开源维护者的记忆收件箱：一次回答，AI 以你的口吻复用**

面向开源维护者的收件箱应用：从 GitHub issues、YouTube 评论和论坛帖子收集问题，维护者标记回答后存入 Hindsight 长期记忆，后续草稿召回历史回答并从编辑中学出 voice/playbook 两类画像；公众 Ask 页仅从已批准的回答生成答案并展示出处，命令与链接逐一比对防编造。问题按重复分组、群组可由一条回答批量起草。FastAPI 应用，Python 3.11+ 运行，支持 Docker 与 Render 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答存入 Hindsight 记忆，草稿召回并从编辑学习 voice/playbook 画像
- 公众 Ask 页仅从已批准回复生成答案并标注出处，不可编造命令
- 重复问题分组，回答一条即可起草其余
- 社区文本按不可信隔离，不进入公开记忆

## 适用场景

- 开源项目维护者减少重复回答相同问题
- 为项目搭建从历史回答生成答案的公众问答页
- 将 GitHub/YouTube/论坛问题聚合到一个收件箱

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: Ember is built for that desk. It gathers questions from **GitHub issues, YouTube comments and forum threads** into 
> L50: - Asks in plain words and gets an answer built from approved replies
> L188: |`GROQ_API_KEY`|Writing drafts (`openai/gpt-oss-120b`, falling back to `openai/gpt-oss-20b`, then Gemini Flash-Lit

## 星数曲线

```mermaid
xychart-beta
    title "udbhav-metla/Ember 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-28"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-28 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `e86d0e9cee2d` · [字段定义](../../DATASET.md)*
