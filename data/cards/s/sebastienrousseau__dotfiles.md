# sebastienrousseau/dotfiles

⭐ 85 · Shell · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/sebastienrousseau/dotfiles) · [官网](https://doc.dotfiles.io/) · 个人维护

**给开发者的 chezmoi 跨平台 dotfiles 管理与 AI CLI 工作流框架**

基于 chezmoi 的声明式 dotfiles 仓库与 `dot` CLI 框架，覆盖多 shell（zsh/bash/fish/nushell/PowerShell）、壁纸驱动的终端主题（CIELAB K-Means 取色、296 个生成主题）、age/SOPS 加密密钥、SSH 多机 fleet apply、自修复与亚秒级启动预算（CI 强制 Linux 150ms/macOS 200ms）。AI 部分：`dot ai` Bubble Tea 驾驶舱管理多个 agent CLI、只读 MCP 服务器（JSON-RPC 2.0 四工具）、MCP 白名单策略审计与 A2A agent card。安装走 SHA-256 校验脚本，另提供 Homebrew/AUR/Scoop/npm/源码途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 壁纸取色生成 296 个主题，WCAG AAA，随 OS 外观切换
- dot ai 驾驶舱统一安装/运行/对话/计量多个 agent CLI
- 只读 MCP 服务器与 mcp-policy 白名单审计
- fleet SSH 多节点管理、漂移检测与 SLSA L3 供应链验证

## 适用场景

- 用 chezmoi 统一管理 macOS/Linux/WSL/Windows 的开发机配置
- 在一个界面里管理 Claude Code/Codex/Aider 等 AI CLI 工具
- 通过 SSH 对多台工作站批量应用配置并检测漂移

## 场景标签

 · 领域:开发者工具/开发环境配置

## 证据(README 行号)

> L91: |**`dot`** (`bin/dot` + `lib/dot`)|Bash dispatcher and shared library — lifecycle, diagnostics, themes, secrets, fl
> L93: |**`dot-ai-tui`** (`defaults/dot_local/share/dot-ai-tui`)|Go Bubble Tea cockpit behind `dot ai`|Install, run, chat 
> L175: |AI and MCP native|Agent profiles (`dot agent mode`), MCP policy and registry audit (`dot mcp`), agent card, check

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/dotfiles 星数(近 5 点)"
    x-axis ["2026-11-06", "2026-11-16", "2026-11-27", "2026-12-05", "2026-12-06"]
    y-axis "stars" 81 --> 86
    line [82, 83, 84, 85, 85]
```

2026-11-06 82 → 2026-12-06 85（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `71088d4ba82b` · [字段定义](../../DATASET.md)*
