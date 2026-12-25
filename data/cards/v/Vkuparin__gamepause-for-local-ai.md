# Vkuparin/gamepause-for-local-ai

⭐ 30 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Vkuparin/gamepause-for-local-ai) · 个人维护

**游戏时自动卸载本地 AI 模型、释放显存的 Windows 托盘工具**

面向在游戏 PC 上运行本地 AI 的 Windows 用户：检测游戏启动后自动让 LM Studio、Ollama 等本地服务器卸载模型以释放 VRAM，游戏结束后恢复加载。对不同服务器采用不同机制——部分通过 API 请求卸载并暂挂新请求，其他（如 llama.cpp、KoboldCpp）通过停止/重启进程实现。提供命名管道的共享 hold 接口，供图像生成器、渲染脚本等程序申请暂停 AI；支持 Scoop 安装，无遥测。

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

- 检测主流启动器游戏并自动暂停/恢复本地 AI 服务器
- 支持 LM Studio、Ollama、Hermes、Basalt、llama.cpp、KoboldCpp
- 共享 hold 接口（--hold-acquire/--hold-release）供任意程序释放 GPU
- 崩溃后可从磁盘保存的状态恢复暂停内容

## 适用场景

- 玩 3A 游戏前自动卸载本地 LLM 释放显存
- 图像生成或视频渲染脚本在渲染期间临时腾出 GPU
- 游戏结束后自动恢复 AI 服务器继续使用

## 场景标签

 · 领域:本地 AI 基础设施/系统工具

## 证据(README 行号)

> L9: GamePause is a small Windows tray app for people who run local AI on their gaming PC. When a game starts, it unloads
> L15: ## Works with
> L35: Apps can also check whether AI is running or paused. They can only end their own pause, never yours or a game's, an

## 星数曲线

```mermaid
xychart-beta
    title "Vkuparin/gamepause-for-local-ai 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-06", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 25 --> 31
    line [26, 27, 28, 29, 30, 30]
```

2026-11-26 26 → 2026-12-25 30（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0c649c4b2f64` · [字段定义](../../DATASET.md)*
