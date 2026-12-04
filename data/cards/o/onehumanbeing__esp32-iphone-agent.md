# onehumanbeing/esp32-iphone-agent

⭐ 5,847 · Swift · MIT · 推送 2026-12-03 · [GitHub](https://github.com/onehumanbeing/esp32-iphone-agent) · [官网](https://manina.ai?ref=github) · 个人维护

**用 $7 ESP32 板让视觉模型操控真实 iPhone**

让 AI agent 像人一样操作真实 iPhone 的开源方案：ESP32-S3 板作为 AirPlay 接收端获取屏幕画面（H.264 直传），同时作为 USB/蓝牙 HID 鼠标键盘执行点击与输入；iPhone 上的 App 解码截图后发送给任意 OpenAI 兼容视觉模型，运行 planner/actor 循环完成 tap、swipe、type 等动作，含指针校准、运行回放与轨迹导出。无需越狱、无需常驻电脑；固件可用浏览器一键烧录或 arduino-cli 构建，App 经 TestFlight 安装或自行用 Xcode 编译。另提供 npm CLI 作为 MCP server 供编码 agent 驱动手机。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32-S3 一板承担 AirPlay 视觉输入与 USB/蓝牙 HID 操作输出
- App 发送截图到任意 OpenAI 兼容视觉 API，支持分别配置 planner 与 actor 模型
- 指针相对移动的闭环校准与断链暂停恢复
- esp32agent CLI 提供 MCP server，可由 Claude Code/Cursor 等驱动

## 适用场景

- 让 AI 自动完成 iPhone 上的应用任务（如语言课程练习）
- 不装 Xcode、不开开发者模式地搭建 iPhone 自动化环境
- 通过 MCP 把真机操作接入编码 agent 工作流

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L16:  An AI agent uses a real iPhone like a person.
> L107: - **Brain — the app.** The app decodes the stream, sends screenshots to any OpenAI-compatible vision model, and ru
> L197: The `esp32agent` CLI (npm, `npx -y esp32agent mcp`) is an MCP server, so a coding agent on your computer can see

## 星数曲线

```mermaid
xychart-beta
    title "onehumanbeing/esp32-iphone-agent 星数(近 26 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 3556 --> 6055
    line [4131, 4153, 4191, 3764, 4681, 4809, 4850, 4888, 4911, 4950, 4990, 5027, 5067, 5106, 5158, 5189, 5227, 5276, 5340, 5361, 5416, 5458, 5566, 5699, 5796, 5847]
```

2026-10-31 4,131 → 2026-12-04 5,847（+1,716）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `bdde9f467180` · [字段定义](../../DATASET.md)*
