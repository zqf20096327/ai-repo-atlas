# lepczynski-cloud/ESP32-PC-Control-Deck

⭐ 44 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/lepczynski-cloud/ESP32-PC-Control-Deck) · [官网](https://sp32-pc-control-deck.lepczynski.it/) · 个人维护

**给 PC 用户：ESP32 触摸副屏显示系统遥测并提供可配置快捷宏**

基于 Elecrow 2.8 英寸 ESP32 触摸屏的开源桌面伴侣设备：屏幕显示 CPU/RAM/GPU/VRAM/网络/磁盘/温度等实时遥测，六个触摸快捷键可打开 ChatGPT、本地 Ollama、语音服务、任务管理器、终端或锁定 PC。快捷键命令与标签在 PC 端 config.json 配置而非硬编码进固件。设备经 USB 串口连接必需的 Python PC 桥接程序以采集遥测与执行宏；固件可由网页端 ESP Web Tools 安装器直接刷入，支持 Windows/macOS/Linux，无 Wi-Fi 与云依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 USB 线同时供电与串口数据传输
- 触摸快捷键的命令与标签在 PC 端配置，不硬编码进固件
- 浏览器 ESP Web Tools 一键安装固件，无需本地 PlatformIO
- PC 桥接本地运行，无需 Wi-Fi、云后端或设备 API key

## 适用场景

- 用桌面副屏实时查看 CPU/GPU/内存等硬件遥测
- 触摸一键打开 ChatGPT、Ollama、终端等常用工具
- 配置自定义宏快捷执行锁屏、任务管理等操作

## 场景标签

 · 领域:硬件/桌面工具

## 证据(README 行号)

> L3: An open-source desktop companion built around the **Elecrow 2.8-inch ESP32 Solo Miner LCD Display**. The touchscreen
> L11: The monitor screen displays CPU, RAM, GPU, VRAM, network transfer, disk statistics, clock and temperatures where se
> L15: The device is a **classic ESP32-WROOM-32 with CH340 USB-to-UART**, not a native USB HID keyboard. Its touch actions

## 星数曲线

```mermaid
xychart-beta
    title "lepczynski-cloud/ESP32-PC-Control-Deck 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-11", "2026-11-19", "2026-11-20", "2026-12-05"]
    y-axis "stars" 37 --> 45
    line [38, 40, 42, 43, 44, 44]
```

2026-11-02 38 → 2026-12-05 44（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `813fb7ce51d1` · [字段定义](../../DATASET.md)*
