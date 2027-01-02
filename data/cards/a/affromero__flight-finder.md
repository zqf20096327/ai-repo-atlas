# affromero/flight-finder

⭐ 204 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/affromero/flight-finder) · [官网](https://flight-finder.org) · 组织维护

**自托管的机票/酒店/租车价格追踪与提醒应用**

在自有实例上运行的应用，覆盖机票、酒店、租车三类价格追踪：后台定期抓取并记录价格历史，支持目标价提醒与新低提醒，提供 Web、CLI、桌面启动器与 PWA 多种入口。自然语言搜索由用户自配的 AI Provider 处理，酒店与租车亦提供结构化表单（不依赖 AI）；抓取在无头 Chromium 中运行，结果区分已验证/未验证价格，预订仍在原服务商完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机票、酒店、租车三类独立追踪器与价格历史记录
- BYOK 接入自有 AI Provider，自然语言生成搜索草稿供人工确认
- 通过 /api/mcp 供 Hermes 等 MCP 客户端查询与管理追踪器
- 桌面应用一键拉起 Docker 栈，手机浏览器 PWA 访问

## 适用场景

- 自托管追踪常飞航线与酒店价格并在降价时收到提醒
- 用自然语言 CLI 命令搜索指定预算的航班
- 多成员家庭分别管理各自的旅行追踪器

## 场景标签

`网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L5: Track flights, hotels, and car rentals independently in one self-hosted app.
> L166: The structured form works without AI. An optional natural-language request
> L68:  alert and inspect the recorded history. The structured hotel form does not use AI.

## 星数曲线

```mermaid
xychart-beta
    title "affromero/flight-finder 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-27", "2027-01-01", "2027-01-02"]
    y-axis "stars" 194 --> 204
    line [195, 196, 197, 198, 199, 200, 201, 202, 203, 203]
```

2026-12-04 195 → 2027-01-02 203（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `8bd50bb9d5b2` · [字段定义](../../DATASET.md)*
