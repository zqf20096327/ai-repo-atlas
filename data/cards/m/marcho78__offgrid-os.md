# marcho78/offgrid-os

⭐ 20 · C · GPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/marcho78/offgrid-os) · [官网](https://offgrid.devsecai.sh) · 组织维护

**ESP32-S3 双协议 LoRa Mesh 固件与手持操作系统，含 AI Agent 模式**

面向 LILYGO T-Deck Plus 与 Heltec V3 两款 ESP32-S3 开发板的统一固件，同一代码库构建，同时支持 MeshCore 与 Meshtastic 协议（一键切换）及 Raw LoRa 模式。提供原生 LVGL 9 触屏 UI、ESP32 直出的移动端 Web Console 与独立 /chat PWA、双协议中继模式（默认关闭）、A/B OTA 升级与失败自动回滚、traceroute 路径诊断。安装无需编译：浏览器 Web Flasher 或 CLI 脚本刷写预编译固件；也支持 PlatformIO 源码构建。GPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单设备同时支持 MeshCore 与 Meshtastic 双协议（一键切换）+ Raw LoRa
- Web Flasher 浏览器刷写与 tools/flash.sh 一条命令刷机，无需编译
- ESP32 直出 Web Console 与 /chat PWA，零外部服务器
- A/B OTA 双槽升级，固件异常自动回滚

## 适用场景

- 给 T-Deck Plus / Heltec V3 刷入双协议 Mesh 固件做离网通信
- 把 Heltec V3 用作 24/7 中继节点
- 通过手机 Web Console 或 /chat PWA 管理 Mesh 节点
- 从源码构建定制固件并运行主机端单元测试

## 场景标签

 · 领域:嵌入式/离网通信

## 证据(README 行号)

> L3: **Unified dual-protocol LoRa mesh firmware & handheld operating system for ESP32-S3** — supporting both **MeshCore**
> L81: - **T-Deck Plus Handheld OS:** Native LVGL 9 UI (25+ screens, 376-glyph Noto Emoji font, trackball + touch + backli

## 星数曲线

```mermaid
xychart-beta
    title "marcho78/offgrid-os 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [16, 17, 20, 20]
```

2026-12-30 16 → 2027-01-02 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `559c087bb36a` · [字段定义](../../DATASET.md)*
