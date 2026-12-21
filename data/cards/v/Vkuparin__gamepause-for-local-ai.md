# Vkuparin/gamepause-for-local-ai

⭐ 28 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Vkuparin/gamepause-for-local-ai) · 个人维护

**Windows 托盘工具：游戏时卸载本地 AI 模型释放显存**

面向在游戏 PC 上运行本地 AI 的用户：检测到游戏启动后，暂停/卸载 LM Studio、Ollama 等本地 AI 服务器的模型以释放显存，游戏关闭后自动恢复。对支持的程序（LM Studio/Ollama/Hermes/Basalt）请求服务器卸载并暂挂新请求，对 llama.cpp、KoboldCpp 等其他服务器则停止进程后再重启。提供共享 hold 命令行接口与命名管道，供其他程序请求暂停 AI；自动识别主流启动器中的游戏，无遥测。提供 Setup.exe 与 Scoop 安装；文件未签名，附带 SHA-256 校验。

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

- 检测游戏启动后卸载模型、游戏结束后自动恢复
- 支持 LM Studio、Ollama、Hermes、Basalt，以及 llama.cpp/KoboldCpp 等进程级启停
- 提供 --hold-acquire/--hold-release 命令行接口与命名管道，供其他程序借用 GPU
- 暂停状态落盘，崩溃重启后可完成恢复；无遥测

## 适用场景

- 玩游戏时释放显存，退出游戏后自动恢复本地 AI 服务
- 运行图像生成或视频渲染前临时释放 GPU 显存
- 编写脚本时通过 hold 接口协调 GPU 使用

## 场景标签

 · 领域:系统工具/本地 AI 运行管理

## 证据(README 行号)

> L9: GamePause is a small Windows tray app for people who run local AI on their gaming PC. When a game starts, it unloads
> L17: - **LM Studio**, **Ollama** and **Hermes**. These are on from the start.

## 星数曲线

```mermaid
xychart-beta
    title "Vkuparin/gamepause-for-local-ai 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-29", "2026-12-06", "2026-12-21"]
    y-axis "stars" 25 --> 29
    line [26, 27, 28, 28]
```

2026-11-22 26 → 2026-12-21 28（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `706ed3a0a4db` · [字段定义](../../DATASET.md)*
