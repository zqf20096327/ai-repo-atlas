# seeARMS/keystone

⭐ 1,779 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/seeARMS/keystone) · [官网](https://keystone.armstr.ng) · 个人维护

**为 UniFi Protect 提供本地 AI 检测与搜索的开源虚拟 AI Key**

面向 UniFi Protect 用户的本地视觉 AI 服务：在自有计算机上运行，模拟 Ubiquiti AI Key/AI Port 硬件接入 Protect。功能包括 Protect 内原生搜索栏的自然语言与图片搜索、事件文字描述、G4/G5 及第三方 ONVIF 摄像头的人脸与车牌识别、语音转写，以及为第三方摄像头提供智能检测。通过 Docker Compose、Home Assistant OS 应用、Homebrew 等多种方式安装。支持 Ollama 视觉模型或 API 提供事件描述；Apache 2.0 许可，不依赖云订阅。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言与参考照片搜索，CPU 上本地运行无需额外设置
- 事件描述、人脸与车牌识别、语音转写等可选功能
- 第三方 ONVIF 摄像头通过虚拟 AI Port 获得智能检测
- 检测描述自动映射到 Protect 内置标签并支持 MQTT/Webhook

## 适用场景

- 在 Protect 中用英文句子搜索摄像头录像
- 为 Reolink 等第三方摄像头补齐智能检测能力
- 本地识别人脸与车牌并归入 Protect 数据库

## 场景标签

`语义搜索` `语音识别` `人脸识别` · 领域:知识与检索

## 证据(README 行号)

> L12: UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recogn
> L29: - **Event descriptions** — *needs a vision model (Ollama or API)*

## 星数曲线

```mermaid
xychart-beta
    title "seeARMS/keystone 星数(近 26 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 444 --> 1900
    line [565, 1066, 1187, 1333, 1425, 1456, 1473, 1483, 1521, 1551, 1566, 1584, 1597, 1613, 1622, 1637, 1643, 1657, 1716, 1731, 1742, 1747, 1765, 1771, 1779, 1779]
```

2026-12-05 565 → 2027-01-02 1,779（+1,214）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d6b9c5086091` · [字段定义](../../DATASET.md)*
