# noah-thing/open-cursor

⭐ 75 · TypeScript · MIT · 推送 2026-11-21 · [GitHub](https://github.com/noah-thing/open-cursor) · [官网](https://opencursor.org) · 个人维护

**开源 AI 代码编辑器，用你自己的 API key 或订阅运行**

基于 Code - OSS 的分支编辑器，内置 Agent（Agent/Plan/Debug/Ask 四模式与自主权限档位）、Tab 多行补全、Cmd+K 内联编辑、按 hunk/文件/全部撤销的 diff 审查与检查点恢复，代码库本地索引支持语义搜索，兼容 VS Code 扩展、主题与设置及 Cursor 项目规则。模型来源分四类：免费模型/密钥、Claude Code 等 CLI 订阅、本地模型（Ollama/LM Studio/自定义 OpenAI 兼容服务器）、API key；请求从本机直连提供方，无账号无中间服务器。macOS/Windows/Linux 提供安装脚本与安装包，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Agent 四模式与自主权限档位（询问/白名单/Auto/完全访问）
- 四种模型接入：免费模型、CLI 订阅、本地 Ollama/LM Studio、API key
- 每次编辑生成 diff 可按 hunk/文件/全部撤销，消息即检查点可恢复
- @ 引用文件/符号/git/lint/网页/图片，本地索引驱动语义搜索

## 适用场景

- 在编辑器里用自己的 API key 或已登录的 CLI 订阅跑 coding agent
- 用本地 Ollama 模型做 Tab 补全与代码库语义搜索
- 从 Cursor 迁移项目，保留规则与操作习惯
- 无中间代理服务器、请求直连模型提供方的开发环境

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  An AI code editor that runs on your own model, key or subscription.
> L26: OpenCursor is a fork of Code - OSS with an agent, Tab completion and inline editing built in. It is laid out the wa
> L28: What sets it apart is who you pay. Point it at an API key, a model running on your machine, or the Claude Code, Cod

## 星数曲线

```mermaid
xychart-beta
    title "noah-thing/open-cursor 星数(近 19 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 12 --> 80
    line [17, 44, 50, 51, 52, 54, 55, 56, 57, 58, 59, 61, 65, 68, 69, 70, 73, 74, 75]
```

2026-11-02 17 → 2026-12-07 75（+58）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `b6d96f7a3928` · [字段定义](../../DATASET.md)*
