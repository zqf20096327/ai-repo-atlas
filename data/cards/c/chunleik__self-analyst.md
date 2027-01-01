# chunleik/self-analyst

⭐ 14 · Java · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/chunleik/self-analyst) · [官网](https://chunleik.github.io/self-analyst/) · 个人维护 · 中文 README

**本地优先的个人活动记录分析桌面应用，接模型总结提问**

Tauri/Java 桌面应用，本地记录前台应用、窗口标题与活动时间，用户在 Dashboard 回顾日程；接入语言模型（API Key 或 ChatGPT 登录）后可生成日/半日汇总、组织工作历史并在聊天中追问。数据仅存本地，标题字段白名单化，不存正文、截图与文件内容；支持按应用停止采集或对模型隐藏。内置 MCP 连接管理、长期记忆、生成文档文件卡与可选 Langfuse 追踪。目前仅提供 Windows 10/11 安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地采集窗口标题与文件元数据，隐私过滤（标题掩码、敏感应用排除、双模式隐藏）
- 模型生成日/半日汇总，失败时段支持聊天内修复与本地编辑校验
- 支持 MCP 服务器接入（逐次确认）、内置 IMAP 邮件集成与长期记忆
- 可发送本地图片（每轮 4 张、20MiB 上限）并生成表格/文档/演示/HTML 文件

## 适用场景

- 回顾一天在各应用上的活动并让模型总结工作内容
- 跨天沉淀项目、主题与目标的个人知识库
- 通过聊天生成表格、文档或演示文稿并下载
- 对隐私敏感的应用停止采集或仅对模型隐藏

## 场景标签

`数据分析` `知识库管理` · 领域:效率与自动化

## 证据(README 行号)

> L7: SelfAnalyst is a local-first tool for analyzing personal activity. It records foreground apps,
> L8: window titles, and activity times to help you review your day. Connect a language model to
> L9: summarize activities, organize your work history, and ask follow-up questions in chat.

## 星数曲线

```mermaid
xychart-beta
    title "chunleik/self-analyst 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-16 12 → 2027-01-01 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1f8cde4ae35b` · [字段定义](../../DATASET.md)*
