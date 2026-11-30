# sebastienrousseau/dotfiles

⭐ 84 · Shell · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/sebastienrousseau/dotfiles) · [官网](https://doc.dotfiles.io/) · 个人维护

**为开发者的多平台工作站提供 chezmoi 管理的 dotfiles 配置框架**

基于 chezmoi 的声明式 dotfiles 发行版，覆盖 macOS、Linux、WSL 与 Windows PowerShell。核心是 `dot` 命令行框架：从壁纸用 K-Means 提取终端配色主题、age/SOPS 加密密钥管理、SSH 批量下发（fleet）、自愈修复与回滚、亚秒级 shell 启动。AI 相关部分包括管理多个 CLI agent 的 TUI 面板、MCP 服务器白名单审计、只读 MCP server 及多 agent 上下文配置生成。安装脚本以 SHA-256 校验锁定，Homebrew/AUR/Scoop/Nix/npm/源码多种途径。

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

- 壁纸驱动主题：CIELAB K-Means 提取配色，生成 296 个主题，WCAG AAA
- `dot ai` Bubble Tea 面板：安装、运行、对话与计量多个 CLI agent
- `dot mcp`：MCP 策略与注册表审计，附只读 JSON-RPC MCP server
- fleet over SSH 多节点管理与 drift 检测、SLSA L3 供应链证明

## 适用场景

- 在 macOS/Linux/WSL 多台机器间统一管理 shell 配置与工具链
- 在一个界面里安装和管理 Claude Code、Codex 等 AI CLI 工具
- 对工作站的 MCP 服务器做白名单与供应链审计
- 通过 SSH 批量给多台主机下发并校验配置

## 场景标签

 · 领域:开发者工具/工作站配置

## 证据(README 行号)

> L5:  Declarative dotfiles for macOS, Linux, WSL, and Windows-native
> L175: |AI and MCP native|Agent profiles (`dot agent mode`), MCP policy and registry audit (`dot mcp`), agent card, check

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/dotfiles 星数(近 4 点)"
    x-axis ["2026-10-28", "2026-11-16", "2026-11-27", "2026-11-30"]
    y-axis "stars" 81 --> 85
    line [82, 83, 84, 84]
```

2026-10-28 82 → 2026-11-30 84（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2d0d39f06205` · [字段定义](../../DATASET.md)*
