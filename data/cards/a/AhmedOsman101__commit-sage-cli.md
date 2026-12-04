# AhmedOsman101/commit-sage-cli

⭐ 66 · TypeScript · GPL-3.0 · 推送 2026-11-20 · [GitHub](https://github.com/AhmedOsman101/commit-sage-cli) · 个人维护

**AI 生成 Conventional Commit 提交信息的终端 CLI 工具**

读取 git diff 后经两条路径生成提交信息：AI 路径将 diff 与上下文发给 11 个供应商（含 OpenAI、Gemini、Ollama）输出结构化消息，支持 conventional/angular/emoji/semantic 等 11 种模板与 BCP-47 多语言；离线路径基于 git diff-index 做确定性静态分析，无需 API key，适配 CI 与无网环境。提供 generate（stdout 输出、可管道）、commit（暂存→预览→提交→推送交互流）与 config 三个子命令，安装途径包括预编译二进制、脚本、AUR、Windows 安装器与源码编译。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 与离线静态分析双路径，离线路径无 API key、无网络
- 11 种提交消息模板与自定义语言（BCP-47）
- generate 输出可管道，支持 CI 中 generate --offline | git commit -F -
- 6 平台预编译二进制及 DMG/NSIS 安装包

## 适用场景

- 为暂存的 diff 一键生成符合 Conventional Commits 规范的提交信息
- 在无 API key 的 CI 流水线中生成确定性提交信息
- 通过交互流程完成暂存、生成、提交与推送
- 按团队模板（angular/karma/google 等）统一提交信息风格

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L10: Commit Sage turns your `git diff` into a commit message. Two paths, one surface:
> L12: - **AI path** — diff + context -> provider (OpenAI, Gemini, Ollama, … 11
> L15: - **Offline path** — `git diff-index --name-status` -> deterministic conventional

## 星数曲线

```mermaid
xychart-beta
    title "AhmedOsman101/commit-sage-cli 星数(近 8 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-15", "2026-11-16", "2026-11-20", "2026-12-02", "2026-12-04"]
    y-axis "stars" 60 --> 67
    line [62, 61, 62, 63, 64, 65, 66, 66]
```

2026-11-01 62 → 2026-12-04 66（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4fbd9b5e8245` · [字段定义](../../DATASET.md)*
