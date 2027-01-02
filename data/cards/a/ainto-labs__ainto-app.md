# ainto-labs/ainto-app

⭐ 34 · Swift · GPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/ainto-labs/ainto-app) · [官网](https://ainto.app) · 组织维护 · 中文 README

**macOS 原生启动器：应用搜索、剪贴板历史与 AI 命令**

以 Swift + Rust 实现的 macOS 启动器，提供应用模糊搜索、持久化剪贴板历史、文本片段扩展（支持 {date}/{clipboard} 等占位符）及内置 AI 命令。AI 功能通过在本机运行 Claude Code CLI（claude -p）实现，计费走用户自己的 Claude 账户，应用本身不存储 API key。数据本地存放于 ~/.config/ainto/，剪贴板使用 SQLite 存储，无遥测。提供签名公证的 dmg 安装包；从源码构建需 macOS 14+、Xcode 15 与 Rust 工具链。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 应用模糊搜索与 frecency（新近度×频率）排序
- 剪贴板历史持久化，支持文本、图片与文件，XXH3 去重
- 文本片段扩展，支持动态占位符
- AI 命令经本机 Claude Code CLI 运行，不走应用方 API key

## 适用场景

- 快速搜索并启动 macOS 应用
- 在任意应用中粘贴历史剪贴板内容
- 选中文本后一键修正语法、翻译或摘要

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5:  A lightweight, open-source macOS launcher with built-in AI commands.
> L25: |**AI**|Press Tab to chat, or select text → run & replace (Fix Grammar, Translate, Summarize, or your own)|
> L30: > **AI & billing:** Ainto runs the Claude Code CLI on your Mac (`claude -p`), so AI usage is billed to your own Cla

## 星数曲线

```mermaid
xychart-beta
    title "ainto-labs/ainto-app 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-10", "2026-12-12", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 36
    line [30, 33, 34, 35, 34, 34]
```

2026-12-04 30 → 2027-01-02 34（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b03d1ab8905d` · [字段定义](../../DATASET.md)*
