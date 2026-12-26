# gouravraghuwanshi/saturn-agent

⭐ 27 · Kotlin · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/gouravraghuwanshi/saturn-agent) · [官网](https://gouravraghuwanshi.github.io/saturn-agent/) · 个人维护

**在 Android 手机上直接运行的 AI agent，自带 shell 与手机硬件控制**

一个以 Jetpack Compose 构建的 Android 应用，内嵌 Pi agent 运行时（`pi --mode rpc` 进程）与自带的 Linux 环境（Node.js、bash、git、ripgrep、ssh 等以 `lib*.so` 形式打包，可按需下载 Alpine Linux 配合 proot）。分 Daily 与 Code 两种模式：前者生成 PDF/Word/表格等文件、并行研究、联网检索；后者提供计划模式、子任务分工、测试验证与检查点回退。通过 Termux:API 兼容命令控制手电筒、相机、传感器等手机能力。无 root、无 Termux 前置、无服务端，数据仅发往所选 AI 提供商。需要 Android 10+ arm64 设备，从 Releases 下载 APK 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Node.js/bash/git 等工具链，按需下载约 4MB Alpine Linux 并支持 `apk add`/`pip install` 安装额外依赖
- 通过 Termux:API 兼容命令与本地 token 保护桥控制手电筒、相机、位置、通知等手机能力
- Code 模式提供计划模式、scout/planner/reviewer/worker 子任务分工、测试验证与对话分支检查点
- 扩展商店对每个插件做启动测试与回滚，防止单个损坏扩展阻断运行

## 适用场景

- 在手机上给 agent 下达任务后锁屏离开，回来查看完成结果
- 用手机 shell、git 和 SSH 管理代码项目并提交 PR
- 让 agent 在本机生成文档、表格与幻灯片文件
- 通过 cron 式定时任务在应用关闭时执行例行操作

## 场景标签

`编码 Agent` `AI 助手` · 领域:编码与开发

## 证据(README 行号)

> L6: A real AI agent that runs on Android, with a shell, Node, git, Linux and your phone's own hardware.
> L21: Pi is the mind that runs every task. Saturn is the body: an on-device Linux, the phone's senses, and an app made to
> L90: Download the APK from Releases. It needs **Android 10+** on **arm64-v8a**.

## 星数曲线

```mermaid
xychart-beta
    title "gouravraghuwanshi/saturn-agent 星数(近 10 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-09", "2026-12-10", "2026-12-17", "2026-12-21", "2026-12-26"]
    y-axis "stars" 7 --> 28
    line [8, 14, 15, 16, 22, 23, 25, 26, 27, 27]
```

2026-11-28 8 → 2026-12-26 27（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `b36b100261f7` · [字段定义](../../DATASET.md)*
