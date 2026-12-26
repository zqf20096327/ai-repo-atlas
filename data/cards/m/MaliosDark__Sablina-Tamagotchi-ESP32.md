# MaliosDark/Sablina-Tamagotchi-ESP32

⭐ 30 · C · GPL-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/MaliosDark/Sablina-Tamagotchi-ESP32) · [官网](https://sablina.opensable.com) · 个人维护

**ESP32-S3 电子宠物兼 WiFi 安全审计工具，含浏览器模拟器**

基于 ESP32-S3 的双用途设备固件：完整 Tamagotchi 养成玩法，叠加受 Pwnagotchi 启发的 WiFi 审计功能（扫描、混杂模式监听、deauth、WPA 握手捕获、PMKID 提取，导出 hc22000 格式供 hashcat 离线破解）。IDF 变体在设备端运行自训练的 3M 参数 LLM 与 ReAct agent 循环（9 个工具），BLE 支持设备间社交记忆与好感度系统，Telegram 机器人通过 OpenAI 兼容端点远程控制与聊天。提供三个固件变体及全功能浏览器模拟器。README 强调仅限授权渗透测试与教育用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WiFi 审计：扫描/监听/DEAUTH/握手捕获/PMKID 五种模式，导出 hc22000 格式
- 设备端 3M LLM 推理（llama2.c 移植）驱动的 ReAct agent 循环，无云依赖
- BLE 设备间交互：自动打招呼、送礼、好感度等级与 NVS 持久化社交记忆
- Telegram 机器人远程控制 + AI WiFi Advisor（2 分钟限速）

## 适用场景

- 在授权网络下进行 802.11 安全审计与握手捕获
- 养成像素宠物并让其自动执行 WiFi 扫描任务
- 两台设备靠近时通过 BLE 自动社交互动
- 不烧录硬件时在浏览器模拟器中体验全部功能

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L75: Sablina is a dual-purpose ESP32-S3 device: a fully-featured virtual pet **and** a WiFi security auditing tool inspi
> L195: The ESP-IDF branch (`SablinaTamagotchi_2.0_idf/`) runs a full **Observe → Think → Decide → Act** agent loop entire
> L295: Control and chat with Sablina remotely from your phone using **Telegram inline keyboards**,no slash commands neede

## 星数曲线

```mermaid
xychart-beta
    title "MaliosDark/Sablina-Tamagotchi-ESP32 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-27 30 → 2026-12-26 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `0f5501406e47` · [字段定义](../../DATASET.md)*
