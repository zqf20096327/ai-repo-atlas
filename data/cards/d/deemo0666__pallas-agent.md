# deemo0666/pallas-agent

⭐ 137 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/deemo0666/pallas-agent) · [官网](https://pallas-agent.com) · 个人维护 · 中文 README

**iOS/iPad/Mac 个人 AI 助手：代操作已登录应用与 AI 打电话**

以 Swift/SwiftUI 编写的原生个人 AI 代理，覆盖 iPhone、iPad 与 Mac。用户在 Main Chat 中下达任务，代理可在设备上读取屏幕并点击、滑动、输入来操作已登录应用而无需交出密码；可通过 Twilio 号码发起真实 AI 电话并随时人工接管；内置浏览器自动填表；支持设备配对与群聊协作、日历/提醒、定时任务、本地 Linux 虚拟机中运行代码。执行与会话数据留在本机，模型推理直连用户自选的提供方。电话功能需单独配置云端号码与 API key，手机控制组件在 iOS 18–26 需经 Mac 安装器安装且免费签名 7 天过期。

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

- 读取屏幕并模拟点击/滑动/输入，代操作已登录应用而无需提供密码
- AI 电话拨打（Twilio 号码）配实时字幕、监听与人工接管
- 本地 arm64 Linux 虚拟机预装 Python/Node 及 pandas/NumPy/DuckDB 等用于运行脚本
- 多设备配对与端到端加密群聊，可跨 iPhone/iPad/Mac 分派任务

## 适用场景

- 让代理替我在 App 里完成填表、记账、写便签等日常操作
- 让 AI 打电话替我订餐厅并全程监听必要时接管
- 在手机上运行 Python 清洗表格并生成报告文件
- 把任务分派给家里的 iPad 或 Mac 执行并回传结果

## 场景标签

`AI 助手` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  A personal AI agent for iPhone, iPad, and Mac — handles chores in your signed-in apps, on the web, and over the pho
> L6: **Pallas Agent** (pallas-agent.com) is a native Swift and SwiftUI personal AI agent for **iPhone, iPad, and Mac**. E
> L8: Execution, signed-in app sessions, long-term memory, and authorized files stay on your own devices. Model inference 

## 星数曲线

```mermaid
xychart-beta
    title "deemo0666/pallas-agent 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 73 --> 442
    line [103, 104, 144, 265, 409, 412, 120, 318, 406, 136, 137, 137]
```

2026-12-03 103 → 2026-12-31 137（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `82e4801ec503` · [字段定义](../../DATASET.md)*
