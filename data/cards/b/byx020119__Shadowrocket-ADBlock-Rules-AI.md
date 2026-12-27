# byx020119/Shadowrocket-ADBlock-Rules-AI

⭐ 29 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/byx020119/Shadowrocket-ADBlock-Rules-AI) · 个人维护 · 中文 README

**面向中国大陆网络的 Shadowrocket 海外 AI 服务分流规则集**

基于 Johnshall 上游白名单去广告配置、由 GitHub Actions 每日自动重建的 Shadowrocket 分流规则仓库。收录二代/三代 Siri（Apple Intelligence/ChatGPT/PCC）、Meta Muse、Claude、Telegram 推送等 RULE-SET 规则，提供整合 .conf 与单项 .conf 两种导入方式，配置内置三层 DoH DNS 设置并移除 skip-proxy 中的定位域名。使用方式为在 Shadowrocket 中粘贴直链或扫码导入，另注明可复制 .list 直链在 Shadowrocket/Surge/Loon 中按需引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每日自动拉取上游 Johnshall 配置并叠加最新规则
- 收录 Apple Intelligence/Siri、Meta Muse、Claude、Telegram 等分流规则
- 整合 .conf 内置国内外分流三层 DoH DNS
- 提供整合与单项两种导入方式及二维码

## 适用场景

- 在 Shadowrocket 中一键导入整合配置分流海外 AI 服务
- 仅为 Claude 或 Apple Intelligence 等单项服务按需引用规则集
- 在 Surge/Loon 中复制 .list 直链复用规则

## 场景标签

 · 领域:网络工具/代理规则

## 证据(README 行号)

> L6: 面向中国大陆网络环境的 Shadowrocket AI 增强分流配置。基于 Johnshall/Shadowrocket-ADBlock-Rules-Forever 的白名单 + 去广告配置每日自动重建，专为海外 AI 服务与高频网
> L10: |服务 / 模块|说明|纯规则集（`RULE-SET`）|
> L23: - **每日自动同步**：GitHub Actions 每天定时拉取上游 Johnshall 最新白名单去广告配置并叠加最新规则。

## 星数曲线

```mermaid
xychart-beta
    title "byx020119/Shadowrocket-ADBlock-Rules-AI 星数(近 5 点)"
    x-axis ["2026-12-19", "2026-12-23", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 24 --> 30
    line [25, 26, 28, 29, 29]
```

2026-12-19 25 → 2026-12-27 29（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7304de6d74a0` · [字段定义](../../DATASET.md)*
