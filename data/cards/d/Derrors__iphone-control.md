# Derrors/iphone-control

⭐ 222 · Rust · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**MCP 服务器：让 AI agent 经 USB/Wi-Fi 操控真机 iPhone/iPad**

单个 Rust 二进制，在 Linux/macOS 上以守护进程形式持有 iOS 设备，向 Claude Code、Codex 等 MCP 客户端提供 18 个工具（截图、点按、滑动、文本输入、启动/关闭应用、批量执行等）。iOS 27+ 走系统辅助功能与 HID 的原生控制路线，无需 Apple ID 与签名；iOS 17–26 需用免费 Apple ID 签装 WebDriverAgent 并定期重签。支持多设备并行命名实例、人工接管与中途插话、Telegram/Bark 告警，附带浏览器控制页可实时观看屏幕并下发任务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 18 个 MCP 工具，iphone_batch 单次调用最多 20 步
- iOS 27+ 原生控制：免 Apple ID、免签名、约 60 fps 硬件视频
- USB/Wi-Fi 双通道，多设备命名实例并行，断连与重启自恢复
- 人工接管与 task say 中途插话，支付/删除类操作需人工确认

## 适用场景

- 让 Claude Code 或 Codex 代为操作真实 iPhone 上的应用
- 多台 iOS 设备由多个 agent 同时并行驱动
- 浏览器控制页实时观看手机屏幕并远程下发/干预任务
- 无人值守自动化（自动解锁、离线告警、重签 WDA）

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L34: iphone-control gives AI agents direct, reliable control over real iPhones and iPads in **one Rust binary** on Linux
> L40: |**Device control** (core)|A long-running daemon owns the phone over USB or Wi-Fi and serves the MCP tools; recover
> L73: - **On this machine**: Claude Code, Codex or any MCP client over stdio; ships with an official layered Agent Skill 

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 20 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 16 --> 240
    line [34, 37, 39, 40, 41, 42, 44, 45, 52, 53, 57, 90, 91, 97, 126, 174, 194, 202, 214, 222]
```

2026-11-08 34 → 2026-12-05 222（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `563e1cda0402` · [字段定义](../../DATASET.md)*
