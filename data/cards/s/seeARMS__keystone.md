# seeARMS/keystone

⭐ 1,187 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/seeARMS/keystone) · [官网](https://keystone.armstr.ng) · 个人维护

**UniFi Protect 的虚拟 AI Key/AI Port：本地模型实现搜索与事件识别**

以软件形式替代 Ubiquiti AI Key/AI Port 硬件，在自有主机上运行开源模型，接入 UniFi Protect 后提供自然语言与照片检索、事件文字描述、人脸与车牌识别，并可通过可选的虚拟 AI Port 为第三方 ONVIF 摄像头提供智能检测与音频告警。安装方式包括 Home Assistant OS 应用、Docker Compose、Proxmox LXC 与 Debian/Ubuntu 脚本；事件描述需额外配置 Ollama 或 API 视觉端点；声明为非官方社区项目，与 Ubiquiti 无关联。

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

- 自然语言与参考照片检索，本地 CPU 运行无需额外配置
- 事件描述需配置 Ollama 或 API 视觉模型端点
- 虚拟 AI Port 支持最多 10 路 HD ONVIF 第三方摄像头智能检测
- 事件描述自动映射 Protect 内置标签，支持 webhook/MQTT 输出到 Home Assistant

## 适用场景

- 用自有硬件给 UniFi Protect 增加语义搜索和事件描述
- 给 Reolink/Amcrest 等第三方摄像头接入 Protect 智能检测
- 本地识别人脸与车牌并归档到 Protect 的 Faces/Known Vehicles

## 场景标签

`语义搜索` `目标检测` · 领域:知识与检索

## 证据(README 行号)

> L12: UniFi Protect's best AI features — plain-English search, detailed event descriptions, face and license plate recogn
> L26: - **Plain-English & photo search (Find Anything)** — *on by default*
> L29: - **Event descriptions** — *needs a vision model (Ollama or API)*

## 星数曲线

```mermaid
xychart-beta
    title "seeARMS/keystone 星数(近 4 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 503 --> 1249
    line [565, 1066, 1187, 1187]
```

2026-12-05 565 → 2026-12-08 1,187（+622）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `df9f659abe58` · [字段定义](../../DATASET.md)*
