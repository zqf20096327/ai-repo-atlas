# williamslml/gtm-auto-event-tracking

⭐ 4 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/williamslml/gtm-auto-event-tracking) · 个人维护

**自托管的 GA4 事件自动追踪工具：AI 观察网站并提议事件**

Argoz 部署在用户自己的 Cloudflare 账户（含免费计划），使用用户的 ChatGPT 账户分析网站行为：站点装上脚本后，每 10 分钟分析新交互并提议 GA4 事件，用户在 dashboard 审核批准后写入 dataLayer，并可导出含每个活跃事件对应 GA4 标签的 GTM 容器。发送给 ChatGPT 的页面文本会先移除邮箱、电话、姓名等个人数据；不读取表单输入，dataLayer 既有事件只保存名称与参数名。需 Node.js 20+ 与 ADMIN_TOKEN。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 分析网站交互并提议 GA4 事件，人工批准后推送 dataLayer
- 部署于用户自己的 Cloudflare 账户（D1 数据库、KV 缓存、Worker）
- 导出 GTM 容器，每个活跃事件生成一个 GA4 标签
- 发送前清除个人数据，不采集表单输入与参数值

## 适用场景

- 电商网站免手动埋点地上报交互事件到 GA4
- 在 dashboard 审核并管理 AI 提议的事件清单
- 导出 GTM 容器配置后接入自己的标签管理体系

## 场景标签

`网页抓取` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Una herramienta que, con IA, observa tu sitio, propone eventos de GA4 y envía al `dataLayer` los que apruebas.**
> L32: Navega tu sitio con el script puesto: cada 10 minutos Argoz analiza las acciones nuevas y te las propone como event

## 星数曲线

```mermaid
xychart-beta
    title "williamslml/gtm-auto-event-tracking 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-17 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `7ad223e2c4b0` · [字段定义](../../DATASET.md)*
