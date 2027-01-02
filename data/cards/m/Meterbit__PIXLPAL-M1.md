# Meterbit/PIXLPAL-M1

⭐ 36 · C · LGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/Meterbit/PIXLPAL-M1) · [官网](https://meterbitcyb.com) · 组织维护

**ESP32-S3 智能LED显示屏固件：托管网页控制多应用**

面向 ESP32-S3 的开源智能 LED 显示屏固件，驱动 128×64 RGB 点阵面板。基于 ESP-IDF 框架，每个应用作为独立 FreeRTOS 任务运行，用户通过设备自托管的网页在同一 Wi-Fi 下启动和控制应用。内置时钟、新闻、股票、加密货币、足球比分、网络电台、语音问 ChatGPT 等约 19 个应用，部分应用需在应用页面填入对应服务的 API key。需 ESP32-S3（16 MB flash、8 MB PSRAM），仅支持 2.4 GHz Wi-Fi。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | LGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模块化应用框架，每个应用为独立 FreeRTOS 任务，提供模板和 7 个示例应用
- 通过设备自托管的网页在手机/电脑浏览器上控制应用
- 支持绘制文字、图形及 GIF/PNG/SVG 图像，I2S 麦克风输入与 DAC 音频输出
- USB Host 读取 U 盘并从 U 盘更新固件，集成 MQTT

## 适用场景

- 自制一台可联网的 LED 信息显示屏，显示时钟、新闻、行情
- 通过网页切换应用，在面板上展示文字、动画与音频可视化
- 作为 ESP32-S3 FreeRTOS 应用开发的参考与扩展起点

## 场景标签

 · 领域:硬件/IoT

## 证据(README 行号)

> L5: Its firmware is built on the **ESP-IDF** framework, combining ESP-IDF components, Arduino libraries, and custom appl
> L8: The firmware demonstrates how to build network-enabled visual applications such as clocks, news, stock and crypto pr
> L40: |ChatGPT|Ask by voice, hear and read the answer|OpenAI key with credit|

## 星数曲线

```mermaid
xychart-beta
    title "Meterbit/PIXLPAL-M1 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2027-01-02 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b8e91fff31bc` · [字段定义](../../DATASET.md)*
