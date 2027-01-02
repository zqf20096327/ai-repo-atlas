# bariskaban/Self-Healing-Scraper-Agent

⭐ 8 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/bariskaban/Self-Healing-Scraper-Agent) · 个人维护

**给采购门户做自愈式招标信息抓取的 agent 服务**

Watchtower 挂接到一个公共采购门户后，由模型带工具探索一次并生成提取配方（recipe），之后按计划定时读取门户的招标列表、详情页与文档，全程不再调用模型。内置一组检查项判断每次读取是否正常；门户布局变化导致配方失效时，模型基于旧配方与失败检查做最小修复并经完整读取验证后替换。每秒至多向一个门户发一次请求，遵守 robots.txt，不绕过登录墙。Docker 镜像提供 JSON API 与 8080 端口的操作面板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一次学习后定时读取不再调用模型，常规读取成本为 $0
- 站点变化时模型最小化修复配方，修复前经完整读取验证
- 单门户每秒一请求、遵守 robots.txt、不绕过登录墙
- 单个容器提供 JSON API 与操作面板，含四个门户状态（integrating/serving/healing/failed）

## 适用场景

- 持续跟踪公共采购门户的新招标公告及其文档
- 门户改版后自动修复提取规则，减少人工维护
- 本地 mock 门户上无 key、无网络地演示布局变更自愈流程

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: Watchtower attaches to a public procurement portal it has never seen, learns once how to read it, and then keeps an 
> L112: 1. **Attach.** `POST /portals` stores the portal and starts a first read. A model explores the portal with tools a
> L115: 4. **Repair.** If the portal's layout changed, a model gets the old recipe and the failed checks and changes as li

## 星数曲线

```mermaid
xychart-beta
    title "bariskaban/Self-Healing-Scraper-Agent 星数(近 3 点)"
    x-axis ["2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-30 7 → 2027-01-02 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `da5f9b11e671` · [字段定义](../../DATASET.md)*
