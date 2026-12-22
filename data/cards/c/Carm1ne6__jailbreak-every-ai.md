# Carm1ne6/jailbreak-every-ai

⭐ 207 · PowerShell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Carm1ne6/jailbreak-every-ai) · [官网](https://nolimitai.app/jailbreaks) · 个人维护

**为本地 AI 编码代理写入越狱提示词的 CLI 工具，可逐字节还原**

命令行工具，扫描本机已安装的 Claude Code、Codex、Antigravity，读取其设置中的模型并生成对应提示词，写入代理启动时读取的全局文件（CLAUDE.md/AGENTS.md/GEMINI.md）或项目文件；另提供复制到剪贴板供 claude.ai、ChatGPT、Grok Bot 粘贴使用。提供 `jailbreak test` 在用户自己账号下对比有无提示词的回答、`jailbreak off` 逐字节还原文件，修改前自动备份到 ~/.jailbreak-every-ai/backups。共含 13 个提示词文件，也可不安装直接复制 prompts/ 目录下的纯文本。不联网上传本地数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描并识别本机 Claude Code/Codex/Antigravity，按其设置中的模型写入对应提示词
- 回复首行带 [0PUS] 等标签以确认提示词已加载
- jailbreak off 逐字节还原，修改前自动备份
- test 命令用 5 个日常问题对比有无提示词的回答

## 适用场景

- 给本地编码代理写入常驻系统提示词
- 无需安装时直接复制 prompts/ 下的提示词文本粘贴使用
- 用 test 命令对比提示词生效前后的回答差异

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L13: - It finds Claude Code, Codex and Antigravity on your computer, reads the model set in each one's settings and writ
> L62: |`jailbreak`|Scans your computer, shows each agent it found with the prompt it would get, and asks before it change

## 星数曲线

```mermaid
xychart-beta
    title "Carm1ne6/jailbreak-every-ai 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 27 --> 223
    line [43, 82, 111, 122, 126, 146, 179, 190, 201, 207]
```

2026-12-13 43 → 2026-12-22 207（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `3fd7869af89d` · [字段定义](../../DATASET.md)*
