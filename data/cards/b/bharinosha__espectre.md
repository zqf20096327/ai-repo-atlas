# bharinosha/espectre

⭐ 731 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/bharinosha/espectre) · [官网](https://bharinosha.github.io/espectre/) · 个人维护

**给智能家居开发者的 ESP32 Wi-Fi 无接触人体活动检测平台**

espectre 通过分析 2.4 GHz 无线信号的多径扰动，把廉价 ESP32 微控制器固件节点变成无接触房间活动检测器，无需摄像头或穿戴标签。固件动态校准环境噪声阈值，识别人体存在与移动模式，并将实时占用事件发布到智能家居遥测代理。以 git clone 获取源码、python 模块方式运行，自托管在本地机器上，采用 MIT 许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 利用 Wi-Fi 信道状态波动实现无接触人体存在与移动检测
- 无需摄像头或穿戴标签的室内感知方案
- 动态校准环境噪声阈值并发布实时占用事件
- 自托管运行，MIT 许可证

## 适用场景

- 在智能家居系统中接入无接触的房间占用检测
- 不用摄像头实现室内人体活动监测
- 在本地自托管部署 ESP32 传感网络收集占用事件

## 场景标签

 · 领域:物联网/智能家居感知

## 证据(README 行号)

> L13: Radio-frequency channel state fluctuations turn inexpensive ESP32 microcontrollers into contactless room-activity d
> L25: **What is espectre?** — Wi-Fi motion sensing platform for ESP32

## 星数曲线

```mermaid
xychart-beta
    title "bharinosha/espectre 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-30", "2027-01-01"]
    y-axis "stars" 730 --> 737
    line [736, 734, 731, 731]
```

2026-12-26 736 → 2027-01-01 731（-5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `923cafaa5be1` · [字段定义](../../DATASET.md)*
