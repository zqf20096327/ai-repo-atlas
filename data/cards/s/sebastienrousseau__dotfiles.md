# sebastienrousseau/dotfiles

⭐ 85 · Shell · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/sebastienrousseau/dotfiles) · [官网](https://doc.dotfiles.io/) · 个人维护

**面向开发者的跨平台 dotfiles 管理框架，集成 AI CLI 与 MCP 审计**

基于 chezmoi 的声明式 dotfiles 仓库，以 `dot` 命令为入口，提供壁纸驱动的终端主题（CIELAB K-Means 从壁纸提取配色）、加密密钥管理（age/SOPS/Keychain）、多节点 fleet 管理、自愈诊断与亚秒级启动。AI 相关部分包括管理 Claude/Codex/Copilot/Aider 等 CLI 工具的 Bubble Tea 界面、MCP 服务器与策略审计、agent 上下文生成。支持 Homebrew/AUR/Scoop/Nix/npm/源码安装，要求 bash 5.0 与 chezmoi 2.74.1 以上。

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

- `dot ai` 界面统一安装、运行、对话与计费统计 Claude、Codex、Copilot、Aider、OpenCode 等 CLI
- `dot mcp` 对 MCP 服务器做策略/注册表审计，内置 Go stdio MCP server 提供四个只读工具
- 壁纸驱动主题：CIELAB K-Means 提取配色，296 个生成主题，WCAG AAA
- fleet 管理：SSH 多节点状态、漂移检测与 `dot fleet apply`

## 适用场景

- 在多台 macOS/Linux/WSL 机器上统一管理 shell 配置与工具链
- 从一个界面安装和运行多个 AI 编码 CLI 并查看用量
- 在让 agent 接触工作站前先审计 MCP 服务器白名单
- 通过 SSH 对多台主机批量应用配置

## 场景标签

 · 领域:开发者工具/dotfiles 管理

## 证据(README 行号)

> L91: |**`dot`** (`bin/dot` + `lib/dot`)|Bash dispatcher and shared library — lifecycle, diagnostics, themes, secrets, fl
> L94: |**`dot mcp`** (`docs/security/MCP_POLICY.md`)|MCP policy, supply-chain, and registry audit over `mcp-policy.json` 

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/dotfiles 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-11-27", "2026-12-05", "2026-12-08"]
    y-axis "stars" 81 --> 86
    line [82, 83, 84, 85, 85]
```

2026-11-08 82 → 2026-12-08 85（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `99de3736d487` · [字段定义](../../DATASET.md)*
