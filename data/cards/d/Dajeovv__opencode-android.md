# Dajeovv/opencode-android

⭐ 58 · Java · MIT · 推送 2026-11-28 · [GitHub](https://github.com/Dajeovv/opencode-android) · [官网](https://github.com/Dajeovv/opencode-android/releases/latest) · 个人维护

**在 Android 手机上原生运行 opencode 编码代理的非官方客户端**

将 opencode 二进制内嵌进 APK，作为原生 ARM64 进程在手机上启动本地服务器，聊天即界面；代理可读写文件、执行 shell 命令，配合无线 ADB 控制应用与 UI。提供 v1/v2 两个独立 APK：v1 为经典聊天界面（opencode 1.x），v2 为新界面（opencode 2.x，含集成终端、Cloudflare WARP、扫码连 PC）。首次运行解包约 200 MB 工具链（git/python3/node/apt/pkg 等），无需 Termux、PC 或 root。MIT 许可，通过 GitHub Releases 下载 APK 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- opencode 以原生 ARM64 进程内嵌运行，无 Termux、无 PC、root 可选
- APK 内置完整工具链：git、python3+pip3、node、ssh、apt/pkg，可经 pkg install 扩展
- v2 提供集成终端、Cloudflare WARP 开关与扫码/配对链接连接 PC
- opencode 运行时与应用本体均可在频道内自更新，带校验和与启动失败回滚

## 适用场景

- 在无电脑时用手机运行编码代理改文件、跑命令
- 通过无线 ADB 从手机控制其他应用的界面
- 需要 Termux 类 Linux 环境但不想单独安装 Termux

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L22:  Unofficial Android client for opencode. Not affiliated with, endorsed by, or sponsored by the upstream project.
> L30: opencode is a real coding agent, not just a chatbot. It can inspect and edit files, run commands, and — with wirele
> L54: - **Native ARM64 runtime.** opencode is embedded in the APK and runs as a native process. v2 bundles 2.2.7; v1 bund

## 星数曲线

```mermaid
xychart-beta
    title "Dajeovv/opencode-android 星数(近 23 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-12-01"]
    y-axis "stars" 8 --> 62
    line [12, 16, 19, 21, 23, 30, 34, 36, 39, 41, 44, 46, 47, 48, 47, 51, 52, 53, 54, 57, 56, 58, 58]
```

2026-10-27 12 → 2026-12-01 58（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `565e154bc2a0` · [字段定义](../../DATASET.md)*
