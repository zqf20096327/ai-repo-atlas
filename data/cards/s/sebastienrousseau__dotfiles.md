# sebastienrousseau/dotfiles

⭐ 85 · Shell · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/sebastienrousseau/dotfiles) · [官网](https://doc.dotfiles.io/) · 个人维护

**基于 chezmoi 的跨平台开发者工作站配置管理框架**

以 chezmoi 为引擎的 dotfiles 发行版，提供 `dot` 命令行框架与五个卫星组件：壁纸驱动的主题生成（CIELAB K-Means）、AI CLI 管理面板（dot-ai-tui）、MCP 策略审计与只读 MCP server、WASM 沙箱内的证明校验、加密密钥管理（age/SOPS/Keychain）与 SSH 集群应用。安装器经 SHA-256 校验，发布带 SLSA 证明与 Cosign 签名。面向希望声明式管理 macOS/Linux/WSL/Windows 工作站配置的开发者。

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

- 壁纸驱动主题：K-Means 聚类生成 296 个调色板，WCAG AAA 约束
- dot-ai-tui 面板统一安装、运行、对话与计量多个 AI CLI 工具
- 只读 MCP server（四个工具、五资源）供客户端审计工作站策略
- Fleet 多节点管理与 drift 修复，亚秒级 shell 启动并在 CI 中设预算

## 适用场景

- 在多台 macOS/Linux 机器间同步并声明式管理 shell 与工具链配置
- 从一个界面集中管理 Claude、Codex、Copilot 等 AI CLI 工具
- 为接入的 agent 限定 MCP server 白名单并做供应链审计
- 用 age/SOPS/Keychain 策略加密管理工作站密钥

## 场景标签

 · 领域:开发者工具/工作站配置管理

## 证据(README 行号)

> L5:  Declarative dotfiles for macOS, Linux, WSL, and Windows-native
> L91: |**`dot`** (`bin/dot` + `lib/dot`)|Bash dispatcher and shared library — lifecycle, diagnostics, themes, secrets, fl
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
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `389bd2813521` · [字段定义](../../DATASET.md)*
