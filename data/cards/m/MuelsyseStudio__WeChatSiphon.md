# MuelsyseStudio/WeChatSiphon

⭐ 3 · JavaScript · MIT · 推送 2026-12-09 · [GitHub](https://github.com/MuelsyseStudio/WeChatSiphon) · 组织维护 · 中文 README

**给个人用户的微信公众号文章归档与清洗工具**

零外部 npm 依赖、Node.js 22+ 原生实现的微信公众号文章采集与清洗工具，以 Web 工作台、CLI（wxclean/wxsiphon）与本地 MCP 服务三合一形态提供。通过微信读书网页版 CDP 通道拉取全量历史与阅读点赞数据，支持多公众号定时增量订阅、剥离微信尾部脏文本、写入 YAML Frontmatter 与多层去重，输出适配 Obsidian/Notion 与本地知识库的 Markdown。内置单日配额护栏、自动退避与断点续传，数据全部保存在本地。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 微信读书通道全量采集历史文章并附阅读/点赞数
- Markdown 深度清洗：剥离 UI 脏文本、写入 YAML Frontmatter、多层去重
- 本地 MCP 服务（16 个工具，stdio/Streamable HTTP）可接入 AI 客户端
- 企业微信/飞书/钉钉/WxPusher 多通道推送与每日定时日报

## 适用场景

- 把关注的公众号文章归档为带元数据的 Markdown 笔记库
- 为本地 RAG 知识库批量导入公众号内容
- 多公众号定时追更并每日汇总日报推送群聊

## 场景标签

`知识库管理` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L3: > 零外部 `npm` 依赖 · 纯 Node.js 22+ 原生实现 · **Web 工作台 + CLI + 本地 MCP（stdio / Streamable HTTP）** 三合一
> L4: > 将微信公众号文章转化为**无尾部脏字符、带规范 YAML Frontmatter、自动去重、支持多号定时追更**的高质量 Markdown，直接适配 Obsidian / Notion / 本地知识库与 AI RAG。
> L22: - **开箱即用的本地 MCP 服务（16 个工具）**

## 星数曲线

```mermaid
xychart-beta
    title "MuelsyseStudio/WeChatSiphon 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `f6fe161abf24` · [字段定义](../../DATASET.md)*
