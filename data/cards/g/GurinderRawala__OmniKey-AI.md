# GurinderRawala/OmniKey-AI

⭐ 17 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/GurinderRawala/OmniKey-AI) · [官网](https://getomnikey.com) · 个人维护

**给 macOS/Windows 用户的快捷键全局 AI 改写与 Agent 工具**

一款 MIT 许可的桌面 AI 工具，支持在任意应用中选中文本后按快捷键完成改写：提示词增强（⌘E）、语法修正（⌘G）、自定义任务（⌘T）。由常驻 daemon、CLI（omnikey-cli）与桌面客户端（macOS 菜单栏 / Windows 系统托盘）组成，通过 @omniAgent 前缀把任务交给自主 Agent，可执行 shell 命令、读取浏览器标签页、搜索网页、调用已注册的 MCP 服务器。另支持 Telegram 远程任务、定时任务与关键词触发的 Skills。安装需 Node.js 22+，文档主体位于 getomnikey.com。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 任意应用内快捷键改写选中文本（增强/语法/自定义任务）
- @omniAgent 自主 Agent：shell 命令、浏览器会话、网页搜索、MCP 服务器
- 多 LLM 提供商切换，兼容 OpenAI-compatible 开源模型
- Telegram 集成远程运行任务与定时作业

## 适用场景

- 在任意应用里一键润色邮件或文档语法
- 把选中的简单描述增强成结构化 prompt
- 让 Agent 结合浏览器登录页与 MCP 工具完成自动化任务
- 通过 Telegram 远程下发和跟踪 Agent 任务

## 场景标签

`提示工程` `AI 写作` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Select text anywhere. Press a shortcut. AI rewrites it in place.
> L84: - **Multiple LLM providers** — switch between OpenAI, Anthropic, Google Gemini, and OpenAI-compatible open models d
> L110: Select text starting with `@omniAgent` and press `⌘T` / `Ctrl+T` to hand off the task to the autonomous agent. It 

## 星数曲线

```mermaid
xychart-beta
    title "GurinderRawala/OmniKey-AI 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2026-12-31 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1759ea7efc6c` · [字段定义](../../DATASET.md)*
