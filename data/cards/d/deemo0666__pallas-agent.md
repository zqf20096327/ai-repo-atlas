# deemo0666/pallas-agent

⭐ 409 · Swift · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/deemo0666/pallas-agent) · [官网](https://pallas-agent.pages.dev/) · 个人维护 · 中文 README

**跨 iPhone/iPad/Mac 的个人 AI 助手：代打电话、控屏、跑代码**

原生 Swift/SwiftUI 应用，内建移动版 DeepSeek Harness 引擎，本地任务在设备上运行，模型推理用用户选择的在线服务。功能包括：以 Twilio 号码代打真实电话并转写录音、读取屏幕并代操作其他应用、内建 arm64 Linux 虚拟机（bash/Python/Node.js 等）运行脚本处理文件、多设备配对群聊派发任务、日历/提醒与定时任务、内置浏览器代填表单。通过 TestFlight 安装，需 iOS 18+；AI 电话与手机控制需另行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以 Twilio 号码代打真实电话，带实时字幕、录音转写与中途接管
- 屏幕读取+点击/滑动/输入的应用控制，关键操作默认先询问
- 内建 arm64 Linux 虚拟机，预装 Python/Node.js/ pandas/NumPy/DuckDB 等
- 多设备配对与群聊 @-mention 派发任务，结果回传原聊天

## 适用场景

- 让 AI 代打餐厅订位电话并收听/接管通话
- 让手机自动清理表格、生成报告并回传文件
- 在 iPad 上发任务让配对的 Mac 下载安装包并生成网页简报
- 定时自动执行天气播报与提醒任务

## 场景标签

`AI 助手` `GUI 自动化` `浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An AI assistant that works across iPhone, iPad, and Mac
> L6: Each of your devices has its own Pallas. You talk to it in one Main Chat that carries on from day to day, and the wo
> L8: Pallas Agent is a native Swift and SwiftUI app with a mobile-adapted DeepSeek Harness engine built in. The engine an

## 星数曲线

```mermaid
xychart-beta
    title "deemo0666/pallas-agent 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 73 --> 439
    line [103, 104, 144, 265, 409, 409]
```

2026-12-03 103 → 2026-12-11 409（+306）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `d2d9782d4493` · [字段定义](../../DATASET.md)*
