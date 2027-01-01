# chatcomputer/chatcomputer

⭐ 13 · Swift · Apache-2.0 · 推送 2026-11-15 · [GitHub](https://github.com/chatcomputer/chatcomputer) · [官网](https://chatcomputer.github.io/) · 个人维护

**AI 代理操作的 macOS 虚拟机：你对话，它点击打字交付成果**

基于 Apple Virtualization 框架在本机运行隔离的 macOS 虚拟机，由 AI 代理查看屏幕并在 Safari、TextEdit、Calendar、Finder 等真实应用中点击与输入；产出文件经宿主机检查后交付，任务可暂停、取消或人工接管。支持快照恢复、任务中断续跑、不可逆操作前确认。可接入 Anthropic 与 OpenAI 两种协议的多个模型。同一可执行文件兼作 CLI 与 MCP 服务器，供 Claude Code、Codex 等编码代理在一次性 macOS 中测试 GUI。要求 Apple silicon、macOS 27、16GB 内存与约 70GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 代理在隔离 macOS 虚拟机内操作真实应用，宿主侧执行交付检查与输入控制
- 支持 Anthropic 兼容与 OpenAI 兼容两种协议，内置多家模型供应商
- 可执行文件兼作 CLI 与 MCP 服务器，供编码代理调用
- 20 个固定任务与 4.3 小时浸泡测试的历史基线数据

## 适用场景

- 用自然语言让代理在虚拟机中完成表单填写、文件整理等任务
- 让 Claude Code 等编码代理在一次性 macOS 中测试 GUI 应用与安装包
- 隔离运行不可信操作，默认只读共享宿主文件

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L6:  A private macOS virtual machine on your Mac, operated by an AI agent. Delivered files are checked by the host.
> L23: Coding agents get the same Mac: the app is also a command line tool and an MCP server, so Claude Code, Codex and
> L117: Built-in providers are Anthropic, OpenAI, Google Gemini, DeepSeek, xAI, Mistral, Alibaba Qwen,

## 星数曲线

```mermaid
xychart-beta
    title "chatcomputer/chatcomputer 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-13", "2026-12-16", "2026-12-22", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-01"]
    y-axis "stars" 7 --> 14
    line [8, 9, 10, 11, 12, 11, 13, 13]
```

2026-10-30 8 → 2027-01-01 13（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `689a417fb091` · [字段定义](../../DATASET.md)*
