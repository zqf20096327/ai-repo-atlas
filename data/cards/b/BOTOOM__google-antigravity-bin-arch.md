# BOTOOM/google-antigravity-bin-arch

⭐ 71 · Shell · 推送 2026-12-17 · [GitHub](https://github.com/BOTOOM/google-antigravity-bin-arch) · [官网](https://antigravity-arch.edwardiaz.dev/) · 个人维护

**在 Arch/Manjaro 上安装 Google Antigravity IDE 的一键脚本**

面向 Arch Linux 及其衍生发行版（如 Manjaro）用户的非官方打包安装器，覆盖 Google Antigravity IDE 与 Antigravity 2.0 两个产品。提供 curl 一行式安装脚本（内部 clone 仓库、用 makepkg 构建安装 PKGBUILD 包）和本地维护脚本：后者借助 Docker 从 Google 发布元数据拉取最新版本号并更新本地 PKGBUILD。仓库由 GitHub Actions 每 5 小时自动跟踪官方 Linux 下载并更新包定义。README 声明这是非官方包，仅重新打包 Google 官方 .tar.gz。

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

- curl 一行式安装 Antigravity IDE 与 Antigravity 2.0 两个产品
- GitHub Actions 每 5 小时自动更新 PKGBUILD 版本
- 本地 Docker 维护脚本可自行从 Google 元数据检查新版本
- PKGBUILD 重新打包 Google 官方 .tar.gz 归档

## 适用场景

- 在 Arch Linux/Manjaro 上快速装好 Antigravity IDE
- 在官方源更新前自行拉取最新版本并打包安装
- 维护自己的 Antigravity 包构建流程

## 场景标签

 · 领域:开发工具/系统打包

## 证据(README 行号)

> L3: This project allows you to install both **Google Antigravity IDE** and **Google Antigravity 2.0** on Arch Linux (and
> L16: curl -sSL https://raw.githubusercontent.com/BOTOOM/google-antigravity-bin-arch/main/install_antigravity | bash

## 星数曲线

```mermaid
xychart-beta
    title "BOTOOM/google-antigravity-bin-arch 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-12-17"]
    y-axis "stars" 69 --> 72
    line [70, 71, 71]
```

2026-11-18 70 → 2026-12-17 71（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a825f4442bae` · [字段定义](../../DATASET.md)*
