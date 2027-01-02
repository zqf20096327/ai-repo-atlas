# jiripolasek/RegistryEditor

⭐ 37 · C# · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/jiripolasek/RegistryEditor) · [官网](http://registryeditor.jiripolasek.com/) · 个人维护

**现代 Windows 注册表编辑器：标签页浏览、撤销编辑、实时监控**

面向 Windows 管理员的注册表编辑工具，支持标签页浏览、编辑撤销、实时键值监视、异常扫描、权限管理、远程注册表浏览与 hive 备份。0.4.0 预览版加入 Agent 聊天功能，可通过 GitHub Copilot、Codex、Claude Code 或自定义 ACP agent 询问当前键的信息，所有 agent 提出的修改需用户审查确认后才应用。提供 x64 与 ARM64 的安装包及便携 ZIP，当前安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Agent 聊天（预览）支持 GitHub Copilot、Codex、Claude Code 或自定义 ACP agent
- 快照对比、编辑日志回滚与实时键值监视
- 以 PowerShell 或 reg.exe 命令形式导出快照差异
- 提供 x64/ARM64 安装包与便携 ZIP

## 适用场景

- 用标签页和工作区管理日常注册表编辑
- 让 AI agent 解释某个注册表键并在确认后应用修改
- 备份含权限的注册表分支并在临时键下加载检查

## 场景标签

 · 领域:系统管理/桌面工具

## 证据(README 行号)

> L3: Browse the Windows registry in tabs, undo edits, and watch keys change in real time.
> L21: - *Agent chat (preview)* lets you ask about the current key with GitHub Copilot, Codex, Claude Code, or a custom AC
> L54: Direct registry edits apply immediately. Agent proposals require your review and confirmation. See data and permiss

## 星数曲线

```mermaid
xychart-beta
    title "jiripolasek/RegistryEditor 星数(近 10 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 28 --> 38
    line [29, 31, 32, 33, 34, 33, 34, 36, 37, 37]
```

2026-12-14 29 → 2027-01-02 37（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c756f4da1076` · [字段定义](../../DATASET.md)*
