# LimitedEnergyX/atlas-home-command

⭐ 10 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/LimitedEnergyX/atlas-home-command) · [官网](https://limitedenergy.net/atlas) · 个人维护

**本地自托管的家庭状态与受控操作平台，含本地 AI 助手**

面向家庭场景的本地化指挥中心平台，覆盖能源（太阳能、Powerwall、UPS 遥测）、家居状态、设备维护、食品储藏、出行与车辆等模块。本地离线资料库存储设备手册与灾备参考文档，配置本地模型后 AI 可在无互联网情况下基于文档回答问题；多个 bot 助手分工处理家庭协调、文档等事务。AI 请求前经过版本化操作章程检查，服务端独立校验受支持的动作，控制类操作默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 Hermes/Ollama 模型基于离线文档库回答问题，无云端支出
- AI 请求前的操作章程检查与服务端策略独立校验
- 多 bot 分工的运营商助手路由（Chief of Staff 为统一入口）
- Home Assistant/Tesla 等集成需自行配置，部分依赖厂商云

## 适用场景

- 在家中集中查看能源与设备状态并执行受限控制操作
- 无互联网环境下基于本地手册和灾备文档向 AI 提问
- 管理家庭维护记录、储藏与出行事务

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L3: A local-first household command center for energy, home status, library reference, travel, vehicles, pantry, mainten
> L27: There is now a library that can help with medical issues, water issues, and all kinds of problems, both from the eq
> L44: - Local **Hermes / Ollama** answers from device state with $0 cloud spend when local models are configured.

## 星数曲线

```mermaid
xychart-beta
    title "LimitedEnergyX/atlas-home-command 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-07", "2026-12-11"]
    y-axis "stars" 8 --> 11
    line [9, 10, 10]
```

2026-10-18 9 → 2026-12-11 10（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `d0596c3adbe0` · [字段定义](../../DATASET.md)*
