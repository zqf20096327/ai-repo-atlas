# sunmughan/Conzyx

⭐ 10 · Kotlin · MIT · 推送 2026-12-29 · [GitHub](https://github.com/sunmughan/Conzyx) · [官网](https://codeair.tech) · 个人维护

**Android 上的 AI 移动 IDE：手机端 Linux 终端+多智能体编码团队**

运行于 Android 的 AI 软件工程环境，内含 PRoot 实现的无 root Ubuntu 20.04 ARM64 用户空间、多标签代码编辑器、多智能体工程团队（10 种角色）、自主 GitHub 工作流（issue 到 PR、自动合并、发布）、Gradle APK 构建与签名，以及基于 CDP 的 Chromium 浏览器自动化。通过多服务商网关接入 Claude/DeepSeek 等 API。提供 Online（约 150 MB，按需下载运行时）与 Offline（约 1.2 GB，工具链内置）两个 APK 版本，支持 Android 9+ ARM64 设备，无需 root。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 无 root Linux 终端（PRoot Ubuntu 20.04 ARM64）与 Node/Python/Clang 工具链
- 10 角色多智能体工程团队，带 DAG 调度与共享记忆
- 多服务商网关：Anthropic Claude、DeepSeek、OpenRouter 及 OpenAI 兼容端点，配额自动切换
- issue 到 PR 的自主 GitHub 工作流与端上 Gradle APK 构建

## 适用场景

- 在手机上编写代码并通过多智能体协作完成工程任务
- 从手机自动化管理 GitHub issue、PR 与发布流程
- 在端上构建并签名 Android APK
- 在手机上运行多智能体渗透测试并生成报告

## 场景标签

`多智能体` `浏览器自动化` `工作流自动化` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L22: Conzyx is an AI-powered software engineering environment that runs natively on Android. It combines a rootless Linu
> L61: - **Multi-provider gateway**: Anthropic Claude, DeepSeek, OpenRouter, and OpenAI-compatible endpoints with automati

## 星数曲线

```mermaid
xychart-beta
    title "sunmughan/Conzyx 星数(近 4 点)"
    x-axis ["2026-10-18", "2026-10-19", "2026-12-27", "2026-12-30"]
    y-axis "stars" 3 --> 11
    line [4, 5, 10, 10]
```

2026-10-18 4 → 2026-12-30 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `7c11e36ee011` · [字段定义](../../DATASET.md)*
