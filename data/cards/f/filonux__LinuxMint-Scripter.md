# filonux/LinuxMint-Scripter

⭐ 40 · HTML · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/filonux/LinuxMint-Scripter) · [官网](https://filonux.github.io/LinuxMint-Scripter/) · 个人维护

**面向 Linux/Mint 用户的单文件 AI 脚本生成与审计工作台**

单 HTML 文件的 AI 脚本工作台：描述任务生成脚本与文档，或上传脚本做逐行解读与审计。内置 ShellCheck/Ruff 等本地分析、agentic 四步计划、skills 提示与 Dev Log 项目记忆；部署端生成含 cron/systemd 的原子安装/卸载器。模型由用户自选（本地 LM Studio/Ollama 或 OpenAI 兼容云 API/Anthropic），页面 100% 客户端运行，不执行任何生成内容。界面为英语或西班牙语，需自带 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 HTML 文件、无框架无构建步骤、100% 客户端运行
- 13 种脚本语言+HTML，本地 ShellCheck/Ruff/gcc 等静态分析
- agentic 计划、skills、Dev Log 长期记忆与历史版本管理
- 双模型对比与五档 effort 等级，适配小模型上下文

## 适用场景

- 为 Linux Mint 或其他发行版生成符合其包管理器约定的脚本
- 上传已有脚本让模型逐行解释、审计并修复
- 生成后一键安装为 cron 任务或 systemd 服务
- 同一提示发给两个模型，取更优脚本到编辑器

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L16: **LinuxMint Scripter is an AI workshop for Linux scripts, not only a reviewer.** It is a single HTML file (no frame
> L26: You choose the model: a local server (LM Studio, Ollama), any OpenAI-compatible cloud API or Anthropic, with your o

## 星数曲线

```mermaid
xychart-beta
    title "filonux/LinuxMint-Scripter 星数(近 9 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-09", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 34 --> 41
    line [35, 36, 35, 36, 37, 38, 39, 40, 40]
```

2026-11-26 35 → 2026-12-25 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `c594576fe273` · [字段定义](../../DATASET.md)*
