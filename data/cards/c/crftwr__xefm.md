# crftwr/xefm

⭐ 18 · Python · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/crftwr/xefm) · [官网](https://crftwr.github.io/xefm/) · 个人维护

**键盘驱动的双栏文件管理器，内置 AI agent 会话**

XeFM 是一个键盘驱动的双栏文件管理器，以桌面应用（Windows、macOS）和终端 TUI（Windows、macOS、Linux）两种形态运行。核心功能包括 SSH/SFTP、S3、归档当作目录浏览、目录对比同步、重复文件查找、内置查看器与 19 种界面语言。AI 部分：可在标签页中打开 Claude Code、Codex、GitHub Copilot CLI 或 Antigravity CLI，agent 能读取当前选中的文件、搜索远程位置；所有复制/移动/删除操作需用户确认，且硬性禁止 rm/mv。重复请求可保存为 skill 绑定按键。终端版通过 pipx/brew 安装，需 Python 3.11+；桌面版自带 Python。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 AI agent 会话：Claude Code/Codex/GitHub Copilot CLI/Antigravity CLI 在标签页中打开并可读取选中文件
- 硬性安全限制：agent 的每个文件操作需确认，shell 禁止 rm/mv，删除操作被拒绝
- SSH 服务器、S3 桶与压缩归档可像文件夹一样打开
- AI 生成的 skill 落在 ~/.xefm/skills/，可绑定按键一键运行

## 适用场景

- 在文件管理器中直接与 AI agent 对话处理选中的文件
- 通过 SSH/S3 管理远程服务器和云存储文件
- 用 Python 扩展或让 AI agent 代写扩展来定制文件管理器
- 双栏键盘流方式的本地与远程文件对比同步

## 场景标签

 · 领域:桌面工具/文件管理

## 证据(README 行号)

> L5: XeFM — short for *Xenolith File Manager* — is a keyboard-driven dual-pane file manager that runs as a native desktop
> L7: **An AI coding agent works right beside the panes.** Claude Code, Codex, GitHub Copilot CLI or Antigravity CLI opens

## 星数曲线

```mermaid
xychart-beta
    title "crftwr/xefm 星数(近 5 点)"
    x-axis ["2026-12-03", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 14 --> 19
    line [15, 16, 17, 18, 18]
```

2026-12-03 15 → 2027-01-02 18（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `586dc2013e22` · [字段定义](../../DATASET.md)*
