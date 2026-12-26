# TrezzyCode/rusel

⭐ 3 · Rust · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/TrezzyCode/rusel) · 个人维护 · 中文 README

**给 Claude Code 用户的低内存原生 Rust 桌面客户端**

用 Rust 编写的 Windows 桌面应用，在后台运行官方未修改的 Claude Code，自绘窗口不依赖 Electron，空闲内存约 13 MB。功能覆盖代码变更 diff 逐条审批、多会话并行、聊天、26 种 Personas、插件安装前检查、记忆导入与 SSH/WSL 远程运行。登录需付费 Claude 计划、Anthropic API key 或其他 provider；macOS/Linux 仅能从源码构建且未经测试。许可为 Apache-2.0 加 Commons Clause（禁转售）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 在后台运行官方未修改的 Claude Code，无 Electron
- 空闲内存约 13 MB，启动约 0.27 秒
- OpenAI/DeepSeek/Kimi/Gemini/OpenRouter 或本地模型作为其他 provider（beta）
- 多会话并行，diff 卡片一键批准

## 适用场景

- 在 Windows 桌面上一站式使用 Claude Code 管理多个编码会话
- 逐条查看并批准 AI 的文件修改、命令与计划
- 接入其他模型（OpenAI、DeepSeek、本地模型等）进行编码对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L14: Rusel is written in Rust and runs the official, unmodified Claude Code in the background. It draws its own window, 
> L48: OpenAI, DeepSeek, Kimi, Gemini, OpenRouter or a model on your own computer. Claude is the default. Anthropic doesn'

## 星数曲线

```mermaid
xychart-beta
    title "TrezzyCode/rusel 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6f6c54e2fbcb` · [字段定义](../../DATASET.md)*
