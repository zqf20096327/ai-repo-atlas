# BOTOOM/google-antigravity-bin-arch

⭐ 71 · Shell · 推送 2026-12-24 · [GitHub](https://github.com/BOTOOM/google-antigravity-bin-arch) · [官网](https://antigravity-arch.edwardiaz.dev/) · 个人维护

**Arch/Manjaro 上一行安装 Google Antigravity IDE 的脚本**

面向 Arch Linux 及 Manjaro 用户的非官方打包安装项目，提供两条 curl 一行安装脚本，分别安装 Google Antigravity IDE 与 Antigravity 2.0，通过仓库内 PKGBUILD 与 makepkg 构建安装包。GitHub Actions 每 5 小时自动跟踪 Google 官方 Linux 下载并更新包定义；用户也可用本地 Docker 脚本直接从 Google 获取最新版本并构建安装。README 声明为非官方包，重打包 Google 官方 .tar.gz。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两条 curl 一行安装脚本，分别对应 Antigravity IDE 与 2.0
- GitHub Actions 每 5 小时自动更新 PKGBUILD
- 提供基于 Docker 的本地版本检查与更新脚本
- 从 Google 官方 .tar.gz 重打包，支持 makepkg 本地构建

## 适用场景

- 在 Arch Linux/Manjaro 上安装 Google Antigravity IDE
- 官方源未更新时本地拉取最新版本并打包
- 以包管理器方式维护 Antigravity 的安装与升级

## 场景标签

 · 领域:开发者工具/系统打包

## 证据(README 行号)

> L3: This project allows you to install both **Google Antigravity IDE** and **Google Antigravity 2.0** on Arch Linux (and
> L13: This method uses the `PKGBUILD` hosted in this repository, which is automatically updated by GitHub Actions to trac

## 星数曲线

```mermaid
xychart-beta
    title "BOTOOM/google-antigravity-bin-arch 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-27 71 → 2026-12-26 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `81b437b2f3be` · [字段定义](../../DATASET.md)*
