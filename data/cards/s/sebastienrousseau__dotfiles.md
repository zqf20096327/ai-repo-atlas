# sebastienrousseau/dotfiles

⭐ 84 · Shell · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/sebastienrousseau/dotfiles) · [官网](https://doc.dotfiles.io/) · 个人维护

**开发者的跨平台 dotfiles 控制平面：主题/密钥/AI CLI 统一管理**

基于 chezmoi 的声明式 dotfiles 仓库，覆盖 macOS、Linux、WSL 与 Windows 原生 PowerShell，通过 `dot` 命令行提供壁纸驱动的终端主题生成、age/SOPS 加密密钥、SSH 多机 fleet 应用、自愈修复与亚百毫秒启动预算。AI 相关能力包括 `dot ai` TUI 驾驶舱（安装/运行/计量多个 AI CLI）、MCP 策略审计与只读 MCP server、agent 配置分发。安装脚本带 SHA-256 校验，发布附 SLSA 证明与 Cosign 签名，另提供 Homebrew/AUR/Scoop/Nix/npm/源码多种安装途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 壁纸驱动主题：CIELAB K-Means 从壁纸提取配色，生成 296 个主题
- `dot ai` TUI 驾驶舱统一安装、运行、聊天与计量多个 AI CLI
- `dot mcp` 策略审计与只读 MCP server（JSON-RPC 2.0，四个只读工具）
- fleet 多节点管理与 SSH apply、加密密钥与供应链证明

## 适用场景

- 在 macOS/Linux/WSL/Windows 间统一管理 shell 配置与工具链
- 从一个界面安装和管理多个 AI 编码 CLI 并计量用量
- 在 agent 接触 MCP server 前按允许清单审计其策略
- 通过 SSH 对多台工作站批量应用并检测配置漂移

## 场景标签

 · 领域:开发者工具/工作站配置管理

## 证据(README 行号)

> L5:  Declarative dotfiles for macOS, Linux, WSL, and Windows-native
> L93: |**`dot-ai-tui`** (`defaults/dot_local/share/dot-ai-tui`)|Go Bubble Tea cockpit behind `dot ai`|Install, run, chat 
> L175: |AI and MCP native|Agent profiles (`dot agent mode`), MCP policy and registry audit (`dot mcp`), agent card, check

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/dotfiles 星数(近 4 点)"
    x-axis ["2026-10-27", "2026-11-16", "2026-11-27", "2026-11-29"]
    y-axis "stars" 81 --> 85
    line [82, 83, 84, 84]
```

2026-10-27 82 → 2026-11-29 84（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5198ddf23332` · [字段定义](../../DATASET.md)*
