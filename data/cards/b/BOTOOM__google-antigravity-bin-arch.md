# BOTOOM/google-antigravity-bin-arch

⭐ 71 · Shell · 推送 2026-12-18 · [GitHub](https://github.com/BOTOOM/google-antigravity-bin-arch) · [官网](https://antigravity-arch.edwardiaz.dev/) · 个人维护

**为 Arch/Manjaro 用户自动安装 Google Antigravity IDE 的脚本**

面向 Arch Linux 及 Manjaro 等衍生发行版的非官方打包安装器，提供两个产品（Antigravity IDE 与 Antigravity 2.0）的一行 curl 快速安装脚本，通过仓库中的 PKGBUILD 调用 makepkg 构建安装。维护侧由 GitHub Actions 每 5 小时自动跟踪 Google 官方 Linux 下载并更新包定义；用户也可用基于 Docker 的本地脚本直接从 Google 获取最新版本信息并构建更新。安装包本质是对 Google 官方 .tar.gz 归档的重打包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个产品各提供一行 curl 命令快速安装
- GitHub Actions 每 5 小时自动更新 PKGBUILD
- 提供 Docker 本地维护脚本，直接从 Google 检查并安装更新
- 基于 PKGBUILD 与 makepkg 的标准 Arch 打包流程

## 适用场景

- 在 Arch Linux/Manjaro 上安装 Antigravity IDE
- 官方仓库尚未同步新版本时自行拉取最新版构建安装

## 场景标签

 · 领域:开发工具/系统软件分发

## 证据(README 行号)

> L13: This method uses the `PKGBUILD` hosted in this repository, which is automatically updated by GitHub Actions to trac
> L22: 3. Builds and installs the package using `makepkg`.

## 星数曲线

```mermaid
xychart-beta
    title "BOTOOM/google-antigravity-bin-arch 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-21 71 → 2026-12-20 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0ce2f056ef67` · [字段定义](../../DATASET.md)*
