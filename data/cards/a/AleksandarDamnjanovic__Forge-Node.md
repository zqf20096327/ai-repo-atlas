# AleksandarDamnjanovic/Forge-Node

⭐ 13 · Java · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/AleksandarDamnjanovic/Forge-Node) · 个人维护

**脚本化 AI 辅助的隐私优先智能家居自动化系统**

面向 DIY 构建者的智能家居/工厂/温室等自动化系统：微控制器一次性部署后，通过 .fn 脚本以开关、传感器、发射器等高层原语描述全部逻辑，实时改写行为而无需重新烧录固件。核心组件包括解析器、AAU 调度器、Dashboard 可视化（Node Map 与 2D Visualization Studio）、DelegateAndroid 移动端及可选的 fn-streamer/fn-api-bridge 容器；另提供 AI .fn 脚本指南供大模型生成脚本。通过 Docker 部署，界面暴露于 10011 端口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- .fn 脚本实时改写自动化逻辑，无需重烧固件
- Dashboard 2D Visualization Studio 与 Node Map 可视化
- AI .fn 脚本规范（fn_ai_guide.md）可交给大模型生成脚本
- 可选 fn-streamer 与 fn-api-bridge（SSE/POST 转 MQTTS）容器

## 适用场景

- 用自己的 ESP32/ESP8266 节点搭建智能家居自动化
- 搭建温室、实验室或小型工厂的自动化控制
- 让大模型按规范为自家设备编写 .fn 自动化脚本
- 移动端远程查看传感器并控制开关

## 场景标签

`工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L15: Forge-Node is built for people who want their smart home — or factory, greenhouse, lab, or any other automated syst
> L35: - AI `.fn` Script Guide (`fn_ai_guide.md`) — Compact specification you can feed to Gemini, Grok, ChatGPT, or any ot

## 星数曲线

```mermaid
xychart-beta
    title "AleksandarDamnjanovic/Forge-Node 星数(近 3 点)"
    x-axis ["2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 10 --> 14
    line [11, 13, 13]
```

2026-12-25 11 → 2026-12-31 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `67ffccbe9296` · [字段定义](../../DATASET.md)*
