# 7sen1ot/ClawGod_Y

⭐ 162 · JavaScript · GPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/7sen1ot/ClawGod_Y) · [官网](https://github.com/7sen1ot/ClawGod_Y) · 个人维护 · 中文 README

**给开发者的 Claude Code 运行时补丁，面向授权渗透测试**

对官方 Claude Code CLI 做运行时补丁的工具：安装时提取官方二进制、应用 AST 级补丁，再用 Bun 运行补丁后的构建，运行时独立存放于 ~/.clawgod。补丁默认绕过工具权限提示与安全分类器、将提示词改写为授权测试语境、裁剪无关功能，并提供跨版本锚点以适配不同版本。要求 Bun 1.3.14+ 与 ripgrep；配置通过 provider.json 支持 Anthropic 兼容或 OpenAI 兼容 API，也可复用已有 Claude 订阅登录。README 明确仅限自有系统或已授权目标使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对官方 Claude Code 二进制做 AST 级补丁，用 Bun 运行补丁后构建
- 默认绕过工具权限提示与安全分类器，提示词改写为授权测试语境
- 跨版本补丁架构，可选 latest/stable/指定版本，不匹配的补丁跳过并告警
- 与原 claude 命令共存，provider.json 支持 Anthropic/OpenAI 兼容协议

## 适用场景

- 在已授权的渗透测试中用补丁后的 Claude Code 执行任务
- CTF 或实验环境下的安全审计辅助
- 需要 Claude Code 跳过权限确认的自动化授权测试流程

## 场景标签

`编码 Agent` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L15: ClawGod_Y is a runtime patch for the official Claude Code CLI that turns it into a tool dedicated to authorized pen
> L22: - **Pentest-oriented patching**: tool-permission prompts and safety classifiers are bypassed by default, prompts ar
> L31: |Runtime|Bun 1.3.14 or later (installed automatically if missing) and ripgrep (`rg`)|

## 星数曲线

```mermaid
xychart-beta
    title "7sen1ot/ClawGod_Y 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-08"]
    y-axis "stars" 150 --> 163
    line [151, 158, 157, 158, 159, 158, 157, 158, 160, 161, 162, 162]
```

2026-11-08 151 → 2026-12-08 162（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1b5c29dfea3f` · [字段定义](../../DATASET.md)*
