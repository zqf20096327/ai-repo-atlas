# EIGHTfs/DeepSeekHarness-NAS

⭐ 35 · Shell · 推送 2026-12-18 · [GitHub](https://github.com/EIGHTfs/DeepSeekHarness-NAS) · [官网](https://deepseek-ai.github.io/deepseek-harness/) · 个人维护 · 中文 README

**把 DeepSeek Agent 框架 dsh 打包为群晖/飞牛 NAS 套件**

DeepSeek Harness（dsh）Agent 框架的 NAS 适配仓库：为群晖 DSM 生成 .spk、为飞牛 fnOS 生成 .fpk 安装包，原生运行、无需容器。装完提供 Web UI（多模型配置、自定义 OpenAI 兼容端点）、内置反向代理、门户免密与公网 IP 403 限制；配套 start.sh 启停、SSH 下 dsh/pnpm 命令行、按版本隔离的数据目录与迁移脚本、GitHub Actions 自动构建发布，x86_64 与 arm64 双架构。面向在 NAS 上部署运行 dsh 的用户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- DSM .spk 与 fnOS .fpk 原生套件包，无需 Docker
- Web UI 多模型配置与自定义 OpenAI 兼容端点
- 内置反向代理与公网 IP 一律 403 的局域网限制
- 数据按版本目录隔离，附带迁移脚本与回退流程

## 适用场景

- 在群晖或飞牛 NAS 上安装运行 DeepSeek Agent 框架
- 局域网内通过 Web UI 使用多模型聊天/Agent
- 用本地套件源实现自动更新与离线安装

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: DeepSeek Harness（dsh）的 NAS 适配包：群晖 DSM `.spk` / 飞牛 fnOS `.fpk`，在 NAS 原生运行，无需容器。
> L10: |Web UI|多模型配置、自定义 OpenAI 兼容端点|`http://<NAS-IP>:30800`（spk）/ `:3080`（fpk）|
> L38: - 群晖：套件中心 → 手动安装 → 选 `.spk`（DSM 7.0-40851 起，x86_64）；飞牛：应用中心 → 手动安装 → 选 `.fpk`（fnOS 1.1.0 起）。

## 星数曲线

```mermaid
xychart-beta
    title "EIGHTfs/DeepSeekHarness-NAS 星数(近 11 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 24 --> 36
    line [25, 26, 27, 28, 30, 31, 32, 33, 34, 35, 35]
```

2026-11-23 25 → 2026-12-22 35（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `35aa0bff9c19` · [字段定义](../../DATASET.md)*
