# duckmartians/G-Labs-Studio

⭐ 211 · 推送 2026-12-31 · [GitHub](https://github.com/duckmartians/G-Labs-Studio) · [官网](https://duckspace.net/g-labs-studio/) · 组织维护 · 中文 README

**面向创作者的批量 AI 图像/视频生成桌面客户端，用自有账号跑 8 平台**

一款 Windows/macOS 桌面应用，批量调用用户自己的 Google（Flow/Vids/Pics）、ChatGPT、Meta（Vibes/Muse）、Grok、Dreamina 账号生成图像与视频，应用本身不运行模型。提供队列与多线程并行、失败自动重试、Flow Agent 对话式创作、角色库、节点式 Workflow、视频剪辑与去 logo、图像放大等 19 个工具。通过 MCP 与 REST API 供 AI agent 与自动化平台推送任务。按 Basic/Plus/Max 分层，Max 解锁 MCP/REST，需 Google Chrome 与网络连接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 批量生成：粘贴 prompt 列表（支持 .txt/Excel 导入），多线程并行并自动重试
- 8 个平台账号接入：Google Flow/Vids/Pics、ChatGPT、Meta Vibes/Muse、Grok、Dreamina
- MCP server 与本地 REST API，供 Claude Code/Codex/Cursor 与 n8n 等推送任务
- 19 个工具：Workflow 节点画布、视频剪辑、SRT 幻灯片、去 logo、图像放大

## 适用场景

- 用自己的订阅账号批量生成营销图集与短视频
- 用角色库保持多场景角色一致性
- 把生成任务接入 n8n/Make 自动化流水线
- 对生成的视频做剪辑、拆分与去水印

## 场景标签

`工作流自动化` `视频生成` `图像生成` · 领域:效率与自动化

## 证据(README 行号)

> L30: Batch AI image and video app for 8 platforms (Google Flow, Vids, Pics, GPT Image, Meta Vibes, Meta Muse, Grok, Drea
> L247: No. G-Labs Studio runs no AI models; it automates actions on the Google, ChatGPT, Meta, Grok and Dreamina accounts
> L191: Connect an AI agent with one prompt: Claude Code, Codex or Cursor installs the MCP itself, then creates images and

## 星数曲线

```mermaid
xychart-beta
    title "duckmartians/G-Labs-Studio 星数(近 11 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 8 --> 229
    line [26, 32, 35, 37, 38, 39, 206, 208, 209, 211, 211]
```

2026-12-06 26 → 2027-01-02 211（+185）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `b4a903f83523` · [字段定义](../../DATASET.md)*
