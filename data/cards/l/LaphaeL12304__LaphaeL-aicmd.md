# LaphaeL12304/LaphaeL-aicmd

⭐ 60 · Python · AGPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/LaphaeL12304/LaphaeL-aicmd) · 个人维护 · 中文 README

**在 Linux 终端用自然语言让 ChatGPT/Gemini 执行命令**

一个 Python 编写的 Linux 终端工具：输入 aicmd 启动后，把用户的自然语言请求发送给 ChatGPT 或 Gemini，自动从 AI 回复中提取 Linux 命令，经用户 [Y/n] 确认后执行，并以反馈循环支持多步骤复杂任务。配置存于 ~/.config，默认模型 gpt-4o，需填 API key，支持中英文界面。README 开头声明项目已过时、不推荐使用；自述处于早期阶段，仅在 Ubuntu 22.04 LTS 上测试过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 自动捕获 AI 回复中的 Linux 命令，执行前需用户确认
- 反馈循环支持 AI 多步骤执行复杂任务
- 支持 Gemini 与 ChatGPT，默认模型 gpt-4o
- 中英文双语界面，命令以 / 开头操作程序

## 适用场景

- 在终端用自然语言让 AI 帮忙安装软件
- 让 AI 分步完成创建文件夹等系统操作
- 向 AI 描述问题并让其给出修复命令

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L5: - Enable chat AI to execute commands on linux with feedback-loop for multi-step missions
> L11: - Type `aicmd` in the Linux terminal to start
> L12: - Automatically captures Linux commands in AI responses

## 星数曲线

```mermaid
xychart-beta
    title "LaphaeL12304/LaphaeL-aicmd 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 59 --> 61
    line [60, 60]
```

2026-12-14 60 → 2026-12-15 60（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `3c5a6f4bd948` · [字段定义](../../DATASET.md)*
