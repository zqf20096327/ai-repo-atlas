# tgagor/docker-gemini-cli

⭐ 19 · Dockerfile · GPL-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/tgagor/docker-gemini-cli) · [官网](https://gagor.pro/2025/10/running-gemini-cli-in-a-docker-container/) · 个人维护

**将 Gemini CLI 封装为 Docker 镜像的运行方案**

该仓库将 Google 的 Gemini CLI 打包为自动更新的 Docker 镜像，使用户无需在本机安装 Node.js 及其依赖即可运行 Gemini CLI。README 提供推荐的 shell 函数封装方式（处理目录挂载、权限映射与 TTY 交互）、直接 docker run 用法、Node.js 与 Bun 两种运行时变体，以及 Docker Hub 上的多版本标签；镜像自动进行漏洞扫描，支持 linux/amd64、arm64 与 arm/v7 架构。前提是本机需已安装并运行 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无需本机安装 Node.js，通过 Docker 运行 Gemini CLI
- 提供 shell 函数封装，自动处理挂载、权限与 TTY
- 支持 Node.js 与 Bun 两种运行时变体
- 镜像自动漏洞扫描，多架构与多版本标签

## 适用场景

- 在不想污染本地环境的机器上使用 Gemini CLI
- 在多架构设备（amd64/arm64/armv7）上运行 Gemini CLI
- 通过容器隔离方式管理和更新 Gemini CLI 版本

## 场景标签

 · 领域:开发者工具/容器化

## 证据(README 行号)

> L3: A convenient and isolated way to run the Gemini CLI without needing to install Node.js or its dependencies on your l
> L51: - **Node.js** (default): Available on `linux/amd64`, `linux/arm64`, and `linux/arm/v7`. Use standard tags like `lat

## 星数曲线

```mermaid
xychart-beta
    title "tgagor/docker-gemini-cli 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 18 --> 20
    line [19, 19]
```

2026-11-23 19 → 2026-12-22 19（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3b3fb5732c68` · [字段定义](../../DATASET.md)*
