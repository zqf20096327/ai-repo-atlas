# greyoak111/cccodroid

⭐ 103 · JavaScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/greyoak111/cccodroid) · [官网](https://cccodroid.net) · 个人维护 · 中文 README

**在 Android 手机上原生运行官方 Claude Code 的开发启动器**

面向 Android 8.0+ 设备的第三方启动器，安装并运行未经修改的官方 Claude Code（安装时从 Anthropic 官方渠道下载，对照官方 sha256 校验），无需 root、chroot、proot 或 VM。提供聊天 GUI、终端、文件浏览器/编辑器、Git 面板、APK 构建工具链与定时任务；模型推理在云端进行，代码、文件与工具链保留在本地设备，环境跨会话持久。支持多 provider 与多语言界面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 GUI 运行官方未修改的 Claude Code，无 root/proot
- 内置终端、文件编辑器、Git 面板与 HTML 实时预览
- 定时任务（cron 表达式）与可限制只读/成本/时长的执行
- 显示 Claude 账户配额与 DeepSeek/Kimi 等余额与用量统计

## 适用场景

- 在手机上直接编写、编译 C/C++、运行 Python/Node 并用 git 推送
- 让 AI agent 读取和修改本机文件而非云端沙箱
- 按计划定时让 agent 执行任务
- 在平板上以多栏布局同时查看聊天与工作区

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A development launcher that runs Claude Code on Android phones.** No root, no custom ROM, no chroot / proot / VM.
> L22: > cccodroid is a third-party project and is not affiliated with Anthropic. It runs the **official, unmodified Claud
> L28: cccodroid brings execution back to your own device: the cloud does model inference, while your code, files and tool

## 星数曲线

```mermaid
xychart-beta
    title "greyoak111/cccodroid 星数(近 26 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 12 --> 111
    line [24, 26, 28, 30, 32, 37, 40, 20, 61, 64, 68, 70, 73, 75, 79, 81, 84, 89, 92, 93, 96, 98, 99, 102, 103, 103]
```

2026-10-27 24 → 2026-11-29 103（+79）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `8a89d7b8ebe4` · [字段定义](../../DATASET.md)*
