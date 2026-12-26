# hsbaoyin/AIagent98

⭐ 4 · C · MIT · 推送 2026-12-07 · [GitHub](https://github.com/hsbaoyin/AIagent98) · [官网](https://hsbaoyin.github.io/AIagent98/) · 个人维护 · 中文 README

**给 Windows 98 用户：本地运行的 AI agent 客户端，可操作文件与命令行**

面向 Windows 95/98/ME 的 32 位原生 Win32 AI agent，用 C 与 OpenWatcom 编写。GUI 与控制台两种客户端共享同一 INI 配置，直连任意 OpenAI 兼容端点（含 Ollama 等本地模型），无需中转机或代理。提供 47 个本地工具：读写文件、grep、执行 COMMAND.COM 命令等，受 workspace 沙箱与确认对话框约束；支持 TLS 1.2（BearSSL）、SKILL.md 技能文件、对话压缩与 UTF-8 到 ANSI 代码页转换。提供 dist/ 目录预编译二进制，也可从源码构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 47 个本地工具在 9x 机器上执行，受沙箱与确认对话框约束
- 直连任意 OpenAI 兼容端点，含 Ollama 本地模型，无需中转机
- BearSSL 实现 TLS 1.2 握手，内置 Mozilla 信任锚
- SKILL.md 技能文件作为可插拔的程序性记忆

## 适用场景

- 在老式 Windows 98 机器上与模型对话并让它编辑本地文件
- 让模型在沙箱内执行源码搜索、构建等编码任务
- 通过局域网 Ollama 服务器在无 API key 环境下使用本地模型

## 场景标签

`AI 助手` `编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L13: A native 32-bit Win32 AI **agent** for Windows 9x. It does not just print text
> L17: handshake on a Pentium and talks to any OpenAI-compatible endpoint — Ollama and

## 星数曲线

```mermaid
xychart-beta
    title "hsbaoyin/AIagent98 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-04 3 → 2026-12-26 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fa6ebb24b579` · [字段定义](../../DATASET.md)*
