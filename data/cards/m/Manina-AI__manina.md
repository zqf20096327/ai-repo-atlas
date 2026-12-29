# Manina-AI/manina

⭐ 313 · TypeScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/Manina-AI/manina) · [官网](https://manina.ai/cli) · 组织维护 · 中文 README

**用自研手机操作模型控制真实 iPhone/Android 的 CLI 与 API**

Manina 提供 CLI 与托管 Locate API：发送手机截图与自然语言目标，模型返回点击坐标；任务由账号计费的 Manina-4B-Lite 执行。iPhone 经蓝牙配对后 AirPlay 镜像到 Mac/Windows，Android 经 adb/scrcpy 视频流连接，触控经 UHID 实现。提供 `manina skill install` 供 Claude Code/Codex 等编码 agent 调用，并含 MCP 服务器。需注册 Manina 账号，任务按次计费（每千次 $0.30，新账号 $0.10 体验金）。Skydive 集成为实验性功能，依赖 ChatGPT 账号权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 托管 Locate API：截图+一句话返回点击坐标，100~300ms，ScreenSpot-v2 mobile 96.81%（Manina-4B-HD-1.0 开放权重）
- iPhone 经蓝牙一次配对 + AirPlay 镜像，Android 经 adb/无线调试连接，支持多台手机
- H.264 视频流（约 40ms/帧）读取屏幕，UHID 触控模拟手指点击
- 提供 skill 安装与 MCP 服务器，供 Claude Code、Codex、Cursor 等 agent 驱动手机

## 适用场景

- 让 AI agent 在真实手机上执行设置、购物等操作任务
- 通过 API 把截图变成可点击坐标，集成到手机自动化流程
- 在 Appium/uiautomator2 等测试框架中定位手机界面元素
- 一台电脑同时驱动多台 iPhone 或 Android 做批量操作

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L9: **Hosted API & pricing → manina.ai/llm**: send a phone screenshot and a sentence, get where to tap in 100~300 ms. $0
> L63: |**Manina&#8209;4B&#8209;Lite&#8209;1.0**|The model your tasks run on: Locate & Act for live phone steps, served by
> L170: In `manina`, type what to do, in a sentence, and watch the plan and each step come. While it runs, type to

## 星数曲线

```mermaid
xychart-beta
    title "Manina-AI/manina 星数(近 19 点)"
    x-axis ["2026-12-09", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 344
    line [3, 37, 62, 66, 69, 79, 81, 269, 281, 286, 287, 292, 296, 301, 306, 309, 310, 313, 313]
```

2026-12-09 3 → 2026-12-29 313（+310）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `a29b472eb1d3` · [字段定义](../../DATASET.md)*
