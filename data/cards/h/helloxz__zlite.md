# helloxz/zlite

⭐ 16 · Go · AGPL-3.0 · 推送 2026-11-14 · [GitHub](https://github.com/helloxz/zlite) · [官网](https://note.xiaoz.top/doc/zlite) · 个人维护 · 中文 README

**轻量 CLI AI agent：对话、写代码并用自然语言管理服务器**

单文件二进制的终端 AI agent，体积 <12MB、内存约 20MB，下载即可运行。提供 TUI 界面，内置读写文件、搜索、执行 shell 命令、抓取网页等工具，支持 MCP 服务器工具调用、项目级与全局 skills、会话持久化与恢复、长对话上下文压缩，危险操作需人工确认。可作为 ACP 客户端（Zed 等）的 agent 使用，也可通过自然语言操作 nginx 等服务器软件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单文件二进制 <12MB、约 20MB 内存，下载即用
- 兼容 OpenAI/Anthropic 格式的多模型配置与切换
- 内置文件读写、shell 执行、网页抓取与搜索工具，支持 MCP 与 skills
- ACP 协议可作为 Zed 等客户端的 agent

## 适用场景

- 在终端里进行日常对话和轻量编码
- 用自然语言操作和管理服务器上的 nginx 等服务
- 在 Zed 等 ACP 客户端中接入该 agent

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: Zlite is a lightweight CLI AI agent — small footprint, low memory usage. It's great for everyday conversations and l
> L13: * **Multi-model support**: works with any OpenAI- or Anthropic-compatible model; configure multiple providers and s

## 星数曲线

```mermaid
xychart-beta
    title "helloxz/zlite 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `0bb7499c90dc` · [字段定义](../../DATASET.md)*
