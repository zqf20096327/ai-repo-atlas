# MaliosDark/Sablina-Tamagotchi-ESP32

⭐ 31 · C · GPL-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/MaliosDark/Sablina-Tamagotchi-ESP32) · [官网](https://sablina.opensable.com) · 个人维护

**ESP32-S3 虚拟宠物固件，兼作 WiFi 安全审计工具**

基于 ESP32-S3 的开源固件项目，将电子宠物与 WiFi 审计功能结合。通过原生混杂模式实现被动 802.11 监控、WPA 握手捕获和 PMKID 提取；提供三种固件变体（Arduino、带板载 0.8M 参数 LLM 的 ESP-IDF，以及全功能浏览器模拟器）。设备间的社交记忆通过 BLE 同步，远程控制通过支持 OpenAI 兼容 API 的 Telegram bot 进行。根据自身法律声明，仅限授权渗透测试使用。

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

- 使用 esp_wifi_80211_tx() 和 EAPOL 解析进行 WiFi 审计：扫描、监听、去认证、握手、PMKID 模式
- 板载 0.8M 参数 LLM（llama2.c 移植版）在 ESP32-S3 上运行，无需云端，提供 ReAct 风格的代理循环
- 通过 BLE 与附近设备进行配对检测、聊天泡泡和好感度系统
- 具有完整功能对等性的浏览器模拟器，包含 WiFi 审计模拟

## 适用场景

- 在您拥有或获得书面授权的网络上测试 WPA/WPA2 安全性
- 将捕获的握手/PMKID 数据以 hc22000 格式导出，供 hashcat 使用
- 运行虚拟宠物，具备基于 BLE 的设备对设备社交系统
- 通过 Telegram bot 的内联键盘和 AI WiFi 顾问远程控制宠物

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: ### A pocket-sized WiFi security auditor disguised as a virtual pet, powered by ESP32-S3
> L75: Sablina is a dual-purpose ESP32-S3 device: a fully-featured virtual pet **and** a WiFi security auditing tool inspi
> L195: The ESP-IDF branch (`SablinaTamagotchi_2.0_idf/`) runs a full **Observe → Think → Decide → Act** agent loop entire

## 星数曲线

```mermaid
xychart-beta
    title "MaliosDark/Sablina-Tamagotchi-ESP32 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-03 30 → 2027-01-01 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `ec352e862e10` · [字段定义](../../DATASET.md)*
