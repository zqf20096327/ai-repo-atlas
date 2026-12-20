# jiripolasek/RegistryEditor

⭐ 33 · C# · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jiripolasek/RegistryEditor) · [官网](http://registryeditor.jiripolasek.com/) · 个人维护

**面向 Windows 管理员的现代化注册表编辑器，含 AI 代理聊天**

Windows 注册表编辑器，提供标签页浏览、跨窗口拖拽、编辑撤销、实时键值监视、工作区保存、异常扫描、远程注册表、权限管理与 hive 备份等管理功能。AI 部分：内置 Agent 聊天（预览）可接入 GitHub Copilot、Codex、Claude Code 或自定义 ACP 代理对当前键提问，所有代理提出的修改须经用户审查确认后才会应用。安装提供 x64 与 ARM64 的安装包与便携版 ZIP，安装包未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 标签页浏览、编辑撤销、实时键值变更监视与快照对比
- Agent 聊天接入 GitHub Copilot/Codex/Claude Code/自定义 ACP 代理，改动须经确认
- 异常扫描、子键占用统计、远程注册表与权限管理
- 提供 x64/ARM64 安装包与便携 ZIP，支持 regedit2:// 协议链接

## 适用场景

- 用标签页和实时监视管理日常注册表编辑
- 通过 AI 代理询问某个注册表键的作用并审查其建议修改
- 备份、导入分支并在另一台电脑上浏览远程注册表

## 场景标签

 · 领域:系统工具/桌面工具

## 证据(README 行号)

> L3: Browse the Windows registry in tabs, undo edits, and watch keys change in real time.
> L19: - *Agent chat (preview)* lets you ask about the current key with GitHub Copilot, Codex, Claude Code, or a custom AC
> L52: Direct registry edits apply immediately. Agent proposals require your review and confirmation. See data and permiss

## 星数曲线

```mermaid
xychart-beta
    title "jiripolasek/RegistryEditor 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 28 --> 34
    line [29, 31, 32, 33, 33]
```

2026-12-14 29 → 2026-12-20 33（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `8e57cc24df19` · [字段定义](../../DATASET.md)*
