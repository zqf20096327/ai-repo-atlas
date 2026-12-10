# paulfxyz/mang

⭐ 15 · Rust · MIT · 推送 2026-11-13 · [GitHub](https://github.com/paulfxyz/mang) · [官网](https://mang.sh) · 个人维护

**自然语言生成终端命令的 Rust CLI，确认后执行**

mang.sh（句芒）是一个 Rust 编写的命令行工具：用户用自然语言描述需求，调用 OpenRouter 云端模型或本地 Ollama 生成对应 shell 命令，经用户确认后执行。内置独立于模型的安全门（对 rm -rf、sudo 等破坏性命令改用更谨慎的确认方式）、多轮上下文、命名快捷指令、dry-run 预览与 shell 历史记录。发布为单个约 6 MB 静态二进制，仅链接 libc，覆盖 zsh/bash/fish/PowerShell/cmd 等多种 shell，通过 curl 安装脚本分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言→shell 命令，OpenRouter 云端或 Ollama 本地后端可选
- 本地安全门独立于 AI 模型检查破坏性命令，破坏性操作默认取消
- 单二进制文件（约 6 MB，仅链接 libc），支持多 shell 与多轮上下文
- 命名快捷指令保存/重放、dry-run 预览、反馈精炼循环

## 适用场景

- 忘记 find/rsync/awk 等命令语法时用自然语言快速生成命令
- 离线或隐私敏感环境下用 Ollama 本地生成命令
- 把常用运维命令保存为快捷指令一键重放
- 用 --dry 预览生成的命令而不执行

## 场景标签

`代码生成` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L38: You type what you want in plain English. Gou Mang translates that intent into the exact shell command your machine 
> L111: |🗣️ Natural language|Plain English → shell commands via any OpenRouter model or local Ollama|
> L125: |🏠 Ollama support|Local AI — no API key, no internet, complete privacy|

## 星数曲线

```mermaid
xychart-beta
    title "paulfxyz/mang 星数(近 2 点)"
    x-axis ["2026-12-03", "2026-12-10"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-03 15 → 2026-12-10 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `82ac66407122` · [字段定义](../../DATASET.md)*
