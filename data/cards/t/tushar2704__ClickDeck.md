# tushar2704/ClickDeck

⭐ 3 · C++ · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/tushar2704/ClickDeck) · 个人维护

**为 M5Stack Cardputer-Adv 硬件提供固件与小型应用的固件库**

面向 M5Stack Cardputer-Adv（K132-Adv，ESP32-S3、无 PSRAM）的固件生态，包含 15 个项目：BootHub 启动管理器、SlateOS/OmniDesk 等轻量 OS、KernelLite/RetroDOS shell 与 BASIC VM、多款 Zero-PSRAM 游戏及离线多人 PartyBox。固件经 PlatformIO 构建烧录，或经 BootHub+microSD、浏览器 Web Serial 烧写。公共固件以 AGPL-3.0 开源；赞助者可获得未公开固件与 3D CAD 文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 个针对 K132-Adv 硬件原生编写的固件项目（含 SPEC.md 与内存审计）
- BootHub 保护分区管理器：microSD 或 SoftAP WebUI 加载 .bin 到 ota_0
- 共享 SPI 互斥锁、<100KB 静态 RAM 的 Zero-PSRAM 约束
- 支持 PlatformIO 烧录、microSD 分发与 esptool-js 浏览器烧写三种方式

## 适用场景

- 为 Cardputer-Adv 刷入启动器、操作系统或游戏固件
- 通过手机 WebUI 无线上传 .bin 到 BootHub
- 搭建 12 人手机浏览器接入的离线派对游戏主机

## 场景标签

 · 领域:嵌入式硬件/固件

## 证据(README 行号)

> L10: > **The clean-room open-source firmware ecosystem engineered exclusively for the M5Stack Cardputer-Adv (`SKU: K132-
> L62: - 🛡️ **100% Clean-Room & K132-Adv Native**: Built from scratch around `M5Cardputer (>= 1.1.1)` and `M5Unified (>= 0

## 星数曲线

```mermaid
xychart-beta
    title "tushar2704/ClickDeck 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `968cccf645af` · [字段定义](../../DATASET.md)*
