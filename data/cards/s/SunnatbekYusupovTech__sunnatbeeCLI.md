# SunnatbekYusupovTech/sunnatbeeCLI

⭐ 21 · Shell · MIT · 推送 2026-12-19 · [GitHub](https://github.com/SunnatbekYusupovTech/sunnatbeeCLI) · [官网](https://github.com/SUNNATBEE/sunnatbeeCLI) · 个人维护

**终端 AI CLI 启动器：一条命令安装并运行 47 个 AI 编码代理**

基于 bash 脚本与 fzf 的交互式启动器：输入 aidevix 后从统一菜单选择 AI CLI 代理（Claude Code、Codex、Gemini、Aider、Ollama 等 47 个），未安装的自动安装并给出登录/API 密钥指引，密钥不由本工具保存。面向初学者设计，提供本机使用统计、代理自动更新、--doctor 环境检查、--add 自定义代理、shell 补全与 Windows wrapper（cmd/PowerShell 经 Git Bash 运行）。安装脚本会备份 .bashrc/.zshrc。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 47 个 AI CLI 代理统一交互菜单（fzf，无 fzf 时退回数字菜单）
- 未安装的 CLI 自动安装并显示登录/API 密钥要求（🆓/🔑/💳 标记）
- --doctor 环境检查、--update 批量更新、--add 无代码新增代理
- Windows 经 Git Bash 运行，提供 aidevix.cmd/.ps1 wrapper 与 shell 补全

## 适用场景

- 一条命令在一台新电脑上快速安装并试用多种 AI 编码 CLI
- 不想记忆各 AI CLI 安装命令的初学者统一管理代理
- 用 --free 过滤只查看 22 个免费/开源代理
- 统计本机各代理使用频次并按使用率排序

## 场景标签

 · 领域:开发者工具/LLM CLI 管理

## 证据(README 行号)

> L40: **Aidevix CLI** — terminaldagi 47 ta top AI CLI agentini (Claude Code, Codex,
> L48: > ⚠️ **Aidevix nima — va nima EMAS.** Aidevix faqat **ishga tushirgich (launcher)**:

## 星数曲线

```mermaid
xychart-beta
    title "SunnatbekYusupovTech/sunnatbeeCLI 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-11-21 21 → 2026-12-20 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `1f2553733aa1` · [字段定义](../../DATASET.md)*
