# wenhanting/iphone-ble-agent

⭐ 8 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/wenhanting/iphone-ble-agent) · [官网](https://wenhanting.github.io/iphone-ble-agent/) · 个人维护 · 中文 README

**让任何 Vision LLM 驱动 ESP32-S3 蓝牙键鼠，操控真实 iPhone**

把 ESP32-S3 开发板刷成 BLE 鼠标+键盘 HID 设备，通过 iOS 官方 AssistiveTouch 与蓝牙硬件键盘通道操控 iPhone，无需越狱。主机端 Python Agent 截取屏幕镜像，叠加 Set-of-Mark 编号框与坐标网格及本地 OCR，交由任何 OpenAI 兼容视觉 LLM 生成 JSON 动作指令；固件提供曲线滑动/点击的运动引擎、双串口、多手机校准预设，并含支付/密码/发帖等敏感操作前的安全门。支持浏览器 10 秒烧录、CLI 烧录与 Arduino 源码编译。注意：屏幕捕获目前仅 macOS 完整支持。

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

- BLE 复合 HID（3 键鼠标+6 键键盘），经 iOS 官方 AssistiveTouch 通道，无需越狱
- Set-of-Mark OCR 标注+坐标网格，兼容任何 OpenAI 兼容 VLM 驱动任意 iOS 应用
- 最小加加速度+贝塞尔曲线的自然滑动/点击运动引擎，多机型校准预设
- 敏感操作（支付/密码/删号/公开发布）前自动暂停的人工安全门

## 适用场景

- 给 iPhone 上的 App 做视觉驱动的自动化 UI/QA 测试
- 无越狱环境下用 LLM 代理执行 iOS 界面操作
- 内容研究与嵌入式 AI 研究的物理操控实验平台

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L5: **Turn a $5 ESP32-S3 board into a physical BLE Mouse + Keyboard controller for any real iPhone — powered by any Visi
> L13: iOS intentionally locks down software-level touch injection for third-party automation tools. Instead of jailbreaki
> L31: - **Universal Cross-App Vision Agent**: Overlays numbered OCR bounding boxes (Set-of-Mark) + a 100px coordinate rul

## 星数曲线

```mermaid
xychart-beta
    title "wenhanting/iphone-ble-agent 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-28 3 → 2027-01-02 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4a2f50d05c1b` · [字段定义](../../DATASET.md)*
