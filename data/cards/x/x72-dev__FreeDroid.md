# x72-dev/FreeDroid

⭐ 3 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/x72-dev/FreeDroid) · [官网](https://github.com/ygunasekhar72-ops/FreeDroid/releases/latest) · 个人维护

**在手机上本地运行的 AI 编程 agent 与 Linux 工作台**

面向 Android 的移动端 AI 编程 agent 应用，打包 Python 3.11 与免 root 的 Alpine Linux PRoot 沙箱，使 bash、git、包安装与本地开发服务器在普通 Android 手机上原生运行。接入多家 AI 提供商并支持对话中切换模型；API 密钥经 Android Keystore 以 AES-256-GCM 加密，bash 命令与 MCP 服务器环境在启动前剥离密钥变量。支持图片、压缩包与视频输入，提供前台服务后台执行任务。以 arm64-v8a APK 分发，需 Android 10+；源码构建需 Android Studio/JDK 17。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 打包 Python 3.11 与 Alpine Linux PRoot 沙箱，免 root 本地运行
- 多提供商模型接入与统一模型选择器、对话中切换
- Zero-Key-Exposure：Keystore 加密密钥、bash 环境剥离密钥、输出密文脱敏
- 内建 JSON-RPC 2.0 MCP 传输与 HTTP/stdio MCP 服务器支持

## 适用场景

- 在没有笔记本电脑时用手机规划、编写、测试并部署软件
- 在手机终端跑 bash/git/Python 开发环境
- 启动后台编程任务并切换其他应用，完成后收到通知

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  A 100% on-device AI coding agent and Linux workbench for Android—no laptop, no root, and no cloud lock-in.
> L59: |**On-Device Linux & Python**|Bundled **Python 3.11** (Chaquopy) + unprivileged **Alpine Linux PRoot** sandbox so `
> L61: |**Multi-Provider Model Support**|Connect **ChatGPT / OpenAI** (with live WebSocket `response.steer`), **Anthropic 

## 星数曲线

```mermaid
xychart-beta
    title "x72-dev/FreeDroid 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `99c55ae96ba8` · [字段定义](../../DATASET.md)*
