# Derrors/iphone-control

⭐ 488 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Derrors/iphone-control) · [官网](https://derrors.github.io/iphone-control/en/) · 个人维护 · 中文 README

**让 AI agent 通过 MCP 控制真实 iPhone/iPad 的工具**

单二进制 Rust 程序，内置长驻 daemon 通过 USB 或 Wi-Fi 驱动真实 iPhone/iPad，并以 18 个 MCP 工具暴露给本机或远程 AI 客户端。iOS 27+ 走原生控制路径（无障碍服务读屏、HID 注入、CoreDevice 启动应用），iOS 17–26 经 WebDriverAgent 并自动重签。支持多设备并行命名实例、批量操作、人工中途接管与审批门控，附带可选浏览器控制页实现约 60 fps 实时画面查看与任务下发。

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

- 18 个 MCP 工具与批处理（单次最多 20 步），支持结构化元素树与按文本/ID 点击
- iOS 27+ 原生控制无需在手机上安装任何应用或登录 Apple ID
- 人工主导：暂停、接管、中途插入指令（task say），支付/删除类操作需人工确认
- 支持多设备命名实例并行，daemon 可从拔插、重启与断连中自恢复

## 适用场景

- 让 Claude Code 或 Codex 操作备用 iPhone 执行自动化任务
- 在 Linux 机器上批量并行管理多台 iOS 真机
- QA 场景下查看实时屏幕并中途纠正 agent 操作
- 通过 Web Inspector 检查网页控制台并截图

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L35: iphone-control gives AI agents direct, reliable control over real iPhones and iPads in **one Rust binary** on Linux
> L41: |**Device control** (core)|A long-running daemon owns the phone over USB or Wi-Fi and serves the MCP tools; recover
> L74: - **On this machine**: Claude Code, Codex or any MCP client over stdio; ships with an official layered Agent Skill 

## 星数曲线

```mermaid
xychart-beta
    title "Derrors/iphone-control 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 488
    line [34, 37, 39, 40, 41, 42, 44, 45, 52, 53, 57, 90, 91, 97, 126, 174, 194, 202, 214, 222, 339, 447, 447]
```

2026-11-08 34 → 2026-12-08 447（+413）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `a1705fc79675` · [字段定义](../../DATASET.md)*
