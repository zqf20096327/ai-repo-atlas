# acara-app/plate

⭐ 42 · PHP · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/acara-app/plate) · [官网](https://plate.acara.app) · 组织维护

**自托管饮食/热量/健康追踪器，内置 AI 健康教练**

基于 Laravel 13 与 React/Inertia 的自托管 Web 应用（PWA），用于记录餐食、热量、水、睡眠、运动、血糖、用药与生命体征，数据保存在用户自己的服务器上。日志记录无需 AI key；拍照分析餐食（Snap to Track）与 AI 健康教练对话需用户自备 AI 供应商的 API key。架构上 web 层无状态，AI 调用经队列异步执行并经 WebSocket 流式回传；本地默认 SQLite、Valkey 与 RustFS，无需 Docker。另提供 Telegram 聊天入口与配套 iOS 应用同步 Apple Health。O'Saasy 许可禁止作为竞争性托管服务提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 日志记录无需 AI key，AI 功能（拍照分析、教练对话）需自备 API key
- Telegram 自然语言健康记录（血糖、胰岛素、饮食等转为结构化条目）
- 配套 iOS 应用 Acara Health Sync 同步 Apple Health 数据
- 单体架构：AI 调用异步队列执行，WebSocket 流式回传，可断线重放

## 适用场景

- 在家里或服务器上自托管记录每日饮食、热量与宏量营养
- 通过拍照让 AI 估算餐食营养并给出饮食建议
- 用 Telegram 快速记录血糖、胰岛素等健康指标
- 经 iOS 应用把 Apple Health 数据同步到自己的实例

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L11: Acara Plate is a meal, calorie and health tracker you run on your own computer or server. Log meals with their calo
> L14: - **Snap to Track** photo meal analysis and chat with **Acara**, the AI health coach, use an API key from an AI pro
> L74: Acara Plate is a Laravel 13 application with a React/Inertia frontend and a comprehensive health AI agent built on 

## 星数曲线

```mermaid
xychart-beta
    title "acara-app/plate 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 40 --> 43
    line [41, 42, 42]
```

2026-11-24 41 → 2026-12-23 42（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `9bc24d2a044f` · [字段定义](../../DATASET.md)*
