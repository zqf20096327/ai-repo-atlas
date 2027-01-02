# notef-neighbor/musedive-iphone

⭐ 232 · Swift · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/notef-neighbor/musedive-iphone) · 个人维护

**让 Muse agent 语音操控 iPhone 的开源桥接应用**

开源 iOS 应用，将用户自己的 Muse agent 连接到 iPhone：附近一块 ESP32 开发板刷入固件后充当蓝牙鼠标与键盘，MuseDive 向 agent 共享屏幕截图与识别文本，接收点击、滑动与输入指令，无需越狱。需 iOS 27+ 的 iPhone、支持 BLE 的 ESP32 板、Muse 账号及 SDK token，配对后在无电脑状态下运行。通过 App Store 或自行签名 IPA 安装；项目声明与 Meta、Apple、M5Stack 无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ESP32 经刷固件后作为 BLE 鼠标/键盘向 iPhone 发送输入
- 向 Muse agent 上报屏幕截图与识别文本，接收操作指令
- 提供 App Store 安装与开源 IPA 自签名两种途径
- AssistiveTouch 按钮可运行“Talk to Muse”快捷指令实现语音请求

## 适用场景

- 用语音让 agent 打开应用、点击与输入文字，解放双手
- 在不方便触碰手机时远程完成设置、记录等操作
- 开发者基于源码构建并自定义 iPhone-agent 控制链路

## 场景标签

`GUI 自动化` `语音 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L19: MuseDive connects your iPhone to your own Muse agent. A nearby ESP32 acts as a Bluetooth mouse and keyboard. After 
> L89: Muse can request a screenshot and text recognized on the phone. MuseDive sends these to your Muse VM. The latest sc

## 星数曲线

```mermaid
xychart-beta
    title "notef-neighbor/musedive-iphone 星数(近 12 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 131 --> 241
    line [140, 145, 154, 166, 170, 171, 174, 177, 225, 229, 232, 232]
```

2026-12-20 140 → 2027-01-02 232（+92）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `e3221b5d5f4a` · [字段定义](../../DATASET.md)*
