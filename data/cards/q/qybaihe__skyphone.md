# qybaihe/skyphone

⭐ 1,394 · Rust · MIT · 推送 2026-12-29 · [GitHub](https://github.com/qybaihe/skyphone) · [官网](https://skyphone.dev) · 个人维护

**用语音/文本让 ChatGPT 实时操控 Android 手机屏幕的 Rust 客户端**

提供单二进制 Rust CLI、桌面应用与 Android APK 三种形态：CLI/桌面端通过 ADB（USB、无线或模拟器）捕获手机屏幕，经 WebRTC 推流到 ChatGPT 的 Skydive 实时端点，模型输出由本工具在手机上执行点按、滑动、启动应用等操作；Android 11+ 的独立 APK 可脱离电脑运行。内含 stdio MCP 服务器与 SKILL.md，可注册到 Codex/Claude 等 coding agent 中由其驱动手机。实时控制需付费 ChatGPT 订阅，作者注明非官方接口、后端变更可能导致失效；无确认弹窗与应用白名单，建议先在模拟器或备用设备上试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 屏幕流经 WebRTC 到 Skydive 端点，语音/文本实时控制手机
- MCP 服务器提供 screenshot/tap/swipe/launch_app 等设备工具，可免登录使用
- ADB 设备发现与本地预览不消耗 ChatGPT 配额
- 提供桌面应用（macOS/Windows）、CLI 与独立 Android APK

## 适用场景

- 免手操作手机：说出指令让 AI 打开设置、查看电量
- 把手机接入 coding agent，由 agent 自主诊断并操作设备
- 在模拟器上做自动化手机操作测试

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7: **Set up on your computer in one sentence — control your Android phone by voice with ChatGPT Skydive**
> L24: > **Endpoint & plan requirement:** Live Skydive control is a **third-party client connecting directly to ChatGPT's 
> L185: Register the bundled `skyphone` skill and stdio MCP server once, then let your coding agent diagnose and drive you

## 星数曲线

```mermaid
xychart-beta
    title "qybaihe/skyphone 星数(近 11 点)"
    x-axis ["2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 244 --> 1498
    line [348, 767, 969, 1085, 1153, 1219, 1274, 1351, 1375, 1394, 1394]
```

2026-12-21 348 → 2027-01-02 1,394（+1,046）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `9c91ad4a12ab` · [字段定义](../../DATASET.md)*
