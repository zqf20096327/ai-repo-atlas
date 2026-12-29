# e2sy/opencode

⭐ 70 · PowerShell · MIT · 推送 2026-12-17 · [GitHub](https://github.com/e2sy/opencode) · [官网](https://opencode.ai) · 个人维护

**OpenCode 的人格层套件：一个脚本安装/一键还原固定语气 agent**

面向 OpenCode 平台的 persona 配置套件：通过 Windows 的 Setup.bat 或 macOS/Linux 的 install.sh 安装一个命名主 agent V（固定语气、回复头约定、作为系统提示词的 markdown 定义）、两个只读子 agent（Vault 检索引用、Scout 路线规划）以及 /vkey、/vbench 两个斜杠命令。安装脚本执行备份→复制→合并配置片段→验证四步，合并策略为已有键优先；卸载脚本还原备份并清除套件键。仅绑定 OpenCode 公开文档化配置面，无运行时依赖。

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

- 一个脚本安装、一键还原，卸载后保留旧备份可回退
- 两个只读子 agent（Vault/Scout）与 /vkey、/vbench 斜杠命令
- 仅使用 OpenCode 公开配置面（agents 目录、AGENTS.md、default_agent 键）
- 配置合并采用 union 策略：已有键保留、路径去重

## 适用场景

- 为 OpenCode 会话固定统一的 agent 语气与回复格式
- 在同一配置面上定制并分发自己的 agent persona
- 需要可完全还原的 OpenCode agent 配置实验

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: **V — the carrier** is a persona layer for OpenCode: a named primary agent with a locked voice, a two-line reply he

## 星数曲线

```mermaid
xychart-beta
    title "e2sy/opencode 星数(近 15 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 76
    line [8, 28, 39, 40, 45, 47, 49, 52, 58, 62, 64, 67, 69, 70, 70]
```

2026-12-07 8 → 2026-12-29 70（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `992cab0d11b7` · [字段定义](../../DATASET.md)*
