# lllq-123/phone-for-ai

⭐ 34 · Java · MIT · 推送 2026-11-21 · [GitHub](https://github.com/lllq-123/phone-for-ai) · 个人维护 · 中文 README

**把闲置安卓手机变成 AI agent 可远程操作的工具**

提供自托管服务端、Android 伴侣 APK、MCP 接口与网页远程控制台，使 AI agent 能对一台 Android 14+ 手机执行截图、读取控件树、点按、滑动、中文输入、打开 App 等操作；开启 Root 扩展后支持 shell、文件传输与实时投屏。项目不自带模型，agent 通过 stdio MCP 接入用户自己的 agent；操作循环为截图-动作-新截图，每张截图仅用于一个动作。手机主动连接用户服务器，无需公网入站端口或 USB/ADB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 向 agent 提供手机截图、控件读取、点按、滑动与中文输入能力
- 网页控制台支持实时看屏与触控，v0.2.0 支持旁观再接管
- 手机主动连接自托管 HTTPS 服务端，日常操作不依赖 USB/ADB
- 提供淘宝、美团、小红书等中文 App 操作教程

## 适用场景

- 让 AI agent 在闲置手机上操作已登录的 App 完成日常任务
- 通过网页远程查看和控制手机屏幕
- 给支持 MCP 的 agent 接入真实手机操作能力

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L11: 这里提供从日用版本整理出的**独立 Android 伴侣、服务端、MCP、网页远程控制台和中文教程**。它不自带模型；你继续用自己的 agent，也可以打开网页亲手操作。
> L46: 4. 把 `phone-for-ai mcp` 接到支持 MCP 和图片的 agent。

## 星数曲线

```mermaid
xychart-beta
    title "lllq-123/phone-for-ai 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-12-07", "2026-12-24"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-25 31 → 2026-12-24 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c465790a8874` · [字段定义](../../DATASET.md)*
