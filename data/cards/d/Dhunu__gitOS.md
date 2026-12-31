# Dhunu/gitOS

⭐ 24 · Swift · GPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/Dhunu/gitOS) · [官网](https://gitos.angelsaikia.com) · 个人维护

**按文件夹/仓库自动切换 GitHub 多账户的 macOS 原生 git 客户端**

SwiftUI 编写的原生 macOS git 客户端，核心机制是通过文件夹规则与仓库级覆盖，让多个 GitHub 账户按当前打开的目录自动切换，账户切换用 per-command `-c` 标志实现，不改动 ~/.gitconfig。功能覆盖提交、diff、冲突编辑、PR、issue、stash 查看，以及后台自动更新与主题设置。AI 部分：commit message 与 PR 描述生成可选用已登录的 Claude Code/Codex CLI 或 Anthropic API key，默认关闭。提供 .dmg、Homebrew cask 与源码构建，需 macOS 26+ Apple Silicon。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 Folder Rules（如 ~/Work→工作账户）与仓库级按钮自动切换 GitHub 账户
- 内置 OAuth Client ID 免配置登录，支持 personal access token 与 SSO 配置
- gitos CLI 可作为 git credential helper，让终端/编辑器/coding agent 复用同一账户
- commit message 与 PR 描述生成可接 Claude Code/Codex CLI 或 Anthropic API key

## 适用场景

- 同一台 Mac 上区分工作与个人 GitHub 账户，避免手动切换
- 多组织开发者用 token/SSO 管理私有仓库访问
- 让终端或 coding agent 自动使用文件夹对应的 GitHub 账户

## 场景标签

 · 领域:开发者工具/git

## 证据(README 行号)

> L3: A native macOS git client (SwiftUI, macOS 26+) in the spirit of GitHub Desktop, with
> L4: **multiple GitHub accounts that switch automatically per folder or repo**.
> L81: ✨ commit messages (⌘⇧G) and PR descriptions use whichever you pick in **Settings › AI**: the
> L82: Claude Code or Codex

## 星数曲线

```mermaid
xychart-beta
    title "Dhunu/gitOS 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-15", "2026-12-17", "2026-12-27", "2026-12-31"]
    y-axis "stars" 22 --> 25
    line [24, 23, 24, 23, 24, 24]
```

2026-12-02 24 → 2026-12-31 24（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `36c785860c10` · [字段定义](../../DATASET.md)*
