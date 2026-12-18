# BOTOOM/google-antigravity-bin-arch

⭐ 71 · Shell · 推送 2026-12-17 · [GitHub](https://github.com/BOTOOM/google-antigravity-bin-arch) · [官网](https://antigravity-arch.edwardiaz.dev/) · 个人维护

**Arch/Manjaro 上一键安装 Google Antigravity IDE 的脚本仓库**

面向 Arch Linux 及 Manjaro 等衍生发行版的非官方打包安装器：通过仓库内 PKGBUILD 重打包 Google 官方发布的 .tar.gz，覆盖 Antigravity IDE 与 Antigravity 2.0 两个产品。提供 curl 一行式安装脚本（克隆仓库、检查依赖、makepkg 构建、清理），以及基于 Docker 的本地维护脚本，可从 Google 发布元数据获取最新版本并更新 PKGBUILD。GitHub Actions 每 5 小时自动跟踪官方版本更新。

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

- curl 一行式安装 Antigravity IDE 与 Antigravity 2.0 两个包
- PKGBUILD 由 GitHub Actions 每 5 小时自动更新跟踪官方版本
- Docker 本地维护脚本可自行从 Google 获取最新版本信息
- makepkg 构建安装并自动清理临时文件

## 适用场景

- 在 Arch Linux/Manjaro 上安装 Google Antigravity IDE
- 仓库尚未同步时自行拉取并构建最新版本
- 以包管理方式维护非官方打包的 Google IDE

## 场景标签

 · 领域:操作系统/开发工具链

## 证据(README 行号)

> L3: This project allows you to install both **Google Antigravity IDE** and **Google Antigravity 2.0** on Arch Linux (and
> L13: This method uses the `PKGBUILD` hosted in this repository, which is automatically updated by GitHub Actions to trac

## 星数曲线

```mermaid
xychart-beta
    title "BOTOOM/google-antigravity-bin-arch 星数(近 2 点)"
    x-axis ["2026-11-19", "2026-12-18"]
    y-axis "stars" 70 --> 72
    line [71, 71]
```

2026-11-19 71 → 2026-12-18 71（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `456a830f2a6b` · [字段定义](../../DATASET.md)*
