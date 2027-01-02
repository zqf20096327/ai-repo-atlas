# br3ndonland/dotfiles

⭐ 87 · Shell · MIT · 推送 2027-01-01 · [GitHub](https://github.com/br3ndonland/dotfiles) · 个人维护

**macOS/Linux 开发机自动化配置的 dotfiles 仓库**

个人 dotfiles 仓库：通过 bootstrap.sh 幂等脚本自动设置新机器，包括 Homebrew 安装、Brewfile 批量安装包与应用、mise 工具管理、Git 配置与 SSH/1Password 提交签名、Karabiner 键盘映射（含 Tarmak 过渡 Colemak）。支持多环境配置（env 目录 + symlink.sh 切换），工作与个人机器共享大部分配置、差异部分按环境叠加。从仓库主题与 .codex/config.toml 的配置管理看，其中包含 Codex、Claude Code 等 AI 编码工具的设置文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- bootstrap.sh 幂等脚本一键自动配置新机
- Brewfile 批量管理 Homebrew 包、cask 与 Mac App Store 应用
- env 目录多环境配置切换（symlink.sh）
- 包含 Codex/Claude Code 等编码工具的配置管理

## 适用场景

- 新 Mac 开发机快速自动化初始化
- 工作与个人机器共用一套配置并区分差异
- 管理 mise/Homebrew 开发工具链与 Git 签名配置

## 场景标签

 · 领域:开发者工具/环境配置

## 证据(README 行号)

> L11: This repo contains dotfiles, which are application configuration and settings files. They frequently begin with a d
> L23: `bootstrap.sh` is a shell script to automate setup of a new macOS or Linux development machine. It is _idempotent_,
> L72: An environment only needs the files it uses. The `Brewfile` instead has conditions like `cask "slack" if work`. Cod

## 星数曲线

```mermaid
xychart-beta
    title "br3ndonland/dotfiles 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 86 --> 88
    line [87, 87]
```

2026-12-04 87 → 2027-01-02 87（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `468b13fc7939` · [字段定义](../../DATASET.md)*
