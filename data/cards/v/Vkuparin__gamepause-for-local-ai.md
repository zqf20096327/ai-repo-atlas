# Vkuparin/gamepause-for-local-ai

⭐ 30 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Vkuparin/gamepause-for-local-ai) · 个人维护

**Windows 托盘工具：游戏时暂停本地 AI 服务器释放显存**

面向在游戏 PC 上运行本地 AI 的 Windows 用户：检测到游戏启动时卸载/暂停 LM Studio、Ollama 等本地 AI 服务器的模型以释放 VRAM，游戏结束后恢复。主要启动器游戏自动识别，也可手动添加；提供 CLI 共享 hold 接口，图像生成器、渲染器等程序可请求暂停 AI 并等待显存释放。以 Setup.exe 或 Scoop 安装，本地运行无遥测；会话缓存不保留，暂停状态先写盘、崩溃后可恢复。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 游戏启动自动卸载模型、退出后自动恢复
- 支持 LM Studio、Ollama、Hermes、Basalt，及 llama.cpp/KoboldCpp 进程级停启
- CLI hold 接口供其他程序请求暂停并等待显存释放
- 本地运行、无遥测，暂停状态写盘支持崩溃后恢复

## 适用场景

- 游戏 PC 上本地 LLM 与游戏抢显存时自动让位
- 渲染/图像生成任务前临时腾出 GPU 显存
- 统一管理多个本地 AI 服务器的暂停与恢复

## 场景标签

 · 领域:游戏/系统工具

## 证据(README 行号)

> L9: GamePause is a small Windows tray app for people who run local AI on their gaming PC. When a game starts, it unloads
> L18: - **Basalt** 0.10 or later. GamePause asks the running server to unload and hold new requests, then releases it aft

## 星数曲线

```mermaid
xychart-beta
    title "Vkuparin/gamepause-for-local-ai 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-29", "2026-12-06", "2026-12-23", "2026-12-24"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30]
```

2026-11-25 26 → 2026-12-24 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a20b393e6af6` · [字段定义](../../DATASET.md)*
