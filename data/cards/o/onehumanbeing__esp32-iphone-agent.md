# onehumanbeing/esp32-iphone-agent

⭐ 6,677 · Swift · MIT · 推送 2026-12-31 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai/llm?ref=github) · 个人维护 · 中文 README

**让 AI Agent 控制真实 iPhone/Android 的硬件与软件方案**

由 Manina AI 维护的开源仓库，提供让 Claude Code、Codex 等 AI Agent 操作真实手机的三条路径：Manina CLI（Mac/Windows，无需开发板）、$7 ESP32-S3 开发板（AirPlay 作眼睛、USB/蓝牙 HID 作手）、以及移动端 App。机制为手机屏幕经 AirPlay 镜像到开发板，App 内 planner+actor 模型闭环执行，含指针视觉校准、步骤回放与 AirPlay 音频转录。提供 Locate/Act 定位 API、MCP server、固件与 iOS App 源码构建方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32-S3 开发板充当眼睛（AirPlay H.264 接收）与手（USB/蓝牙 HID）
- 提供 MCP server 与 Claude Code/Codex/Cursor/Cline 等 Agent 的接入配置
- 开源 Locate 定位 API 与 Manina-4B 开源权重（Hugging Face）
- 无需 Mac、无需越狱，支持 iPhone 8 至最新机型与 Android 6.0+

## 适用场景

- 让 AI Agent 在真实手机上自动完成 App 操作任务
- 为手机 App 搭建自然语言端到端自动化测试
- 无 Mac 环境下做 iPhone 自动化
- 通过 MCP 从电脑远程驱动一台真机

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L18:  Let Claude Code, Codex or any AI agent control a real iPhone or Android phone.
> L113: - **Closed-loop brain (the app).** Decodes frames in the background (with Dynamic Island status), runs planner + a
> L170: claude mcp add esp32agent -- npx -y esp32agent mcp

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 5708 --> 6765
    line [5796, 5847, 5880, 5898, 5921, 5960, 6054, 6106, 6122, 6136, 6150, 6183, 6200, 6231, 6259, 6283, 6311, 6352, 6380, 6400, 6427, 6445, 6456, 6473, 6519, 6569, 6677]
```

2026-12-03 5,796 → 2027-01-01 6,677（+881）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f85ade0661ef` · [字段定义](../../DATASET.md)*
