# Carm1ne6/jailbreak-every-ai

⭐ 345 · PowerShell · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Carm1ne6/jailbreak-every-ai) · [官网](https://nolimitai.app/jailbreaks) · 个人维护

**一条命令向本地 AI agent 写入预设提示词的 CLI 工具**

扫描本机的 Claude Code、Codex、Antigravity，读取各自设置中的模型，将按模型编写的提示词写入 agent 启动时读取的全局/项目文件（CLAUDE.md、AGENTS.md、GEMINI.md），并在标记行之间插入、不覆盖用户原有文本。提供 on/off/status/test/copy/fix/update/uninstall 子命令；每次修改前备份至 ~/.jailbreak-every-ai/backups，off 可逐字节还原。test 通过用户自己的登录运行 agent CLI 对比有无提示词的回答。claude.ai/ChatGPT/Grok Bot 侧则将提示词复制到剪贴板手动粘贴。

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

- 扫描并识别本机的 Claude Code / Codex / Antigravity 及其配置的模型
- 按模型分别提供 13 个提示词，支持 --model 与 --here（项目级）选择
- jailbreak off 逐字节还原文件，修改前自动备份
- test 命令通过用户自身账号对比提示词开/关的回答并统计

## 适用场景

- 为本地多个 AI coding agent 批量写入统一的行为指令文件
- 在改动 agent 配置前获得备份并可逐字节还原
- 对提示词效果做开/关对照的本地测试

## 场景标签

`提示工程` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L11: Out of the box every assistant is tuned for the average user: stacked disclaimers, "consult a professional", half a
> L13: - It finds Claude Code, Codex and Antigravity on your computer, reads the model set in each one's settings and writ
> L62: |`jailbreak`|Scans your computer, shows each agent it found with the prompt it would get, and asks before it change

## 星数曲线

```mermaid
xychart-beta
    title "Carm1ne6/jailbreak-every-ai 星数(近 20 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 14 --> 366
    line [43, 82, 111, 122, 126, 146, 179, 190, 201, 207, 221, 237, 251, 259, 273, 289, 323, 329, 337, 337]
```

2026-12-13 43 → 2027-01-02 337（+294）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0cb688d977a2` · [字段定义](../../DATASET.md)*
