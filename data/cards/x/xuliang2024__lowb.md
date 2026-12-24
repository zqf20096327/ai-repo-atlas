# xuliang2024/lowb

⭐ 1,071 · TypeScript · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/xuliang2024/lowb) · [官网](https://lowb.cc) · 个人维护 · 中文 README

**为 AI 订阅与 API 采购提供卡网比价与中转站监控行情**

围绕 AI 订阅与账号采购的行情站点：聚合 1,440+ 自助小店 39,500+ 商品报价，归入 75 个标准品类，对比有货最低价、质保最低价、中位价与 90 天调价历史；另对 170+ API 中转站做 30 天只读心跳探测（可达性、延迟、开放注册）。站点不卖货、不收款、不做担保。本仓库仅开放 React+Vite 前端与单文件零依赖 lowb CLI，后端采集管线不公开；前端默认演示模式零配置可本地运行，亦可接线上公开只读 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 1,440+ 卡网 39,500+ 商品报价，75 个标准品类比价
- 90 天 Change-Only 价格历史与 30 天中转站心跳监测
- 单文件零依赖采购 CLI，可一键接入 Claude Code/Codex/Cursor 等 Agent
- 提供 llms.txt 与 Accept: text/markdown 语义直出供 AI 消费

## 适用场景

- 购买 ChatGPT/Claude 等订阅前查市场中位价与质保最低价
- 开发者横向对比 170+ API 中转站的延迟与 30 天可用率
- 在 Agent 对话里直接查行情、做 90 天避坑背调
- 盯降价补货异动，识别先涨后降与高频断货

## 场景标签

 · 领域:电商行情/比价工具

## 证据(README 行号)

> L5:  以可核验的历史价格、库存与可用率为基准，让每一次 AI 订阅、账号与 API 采购都有据可查。
> L50: |**Lowb CLI & Agent Skill**|单文件零依赖 CLI（自动校验 SHA-256，公开查询免 Key），一键接入 Claude Code / Codex / OpenCode / Cursor 直接完成比价与
> L114:   -> 本开源前端 (React + Vite) / Lowb 单文件 CLI & Agent Skill

## 星数曲线

```mermaid
xychart-beta
    title "xuliang2024/lowb 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 101 --> 1159
    line [189, 515, 710, 845, 877, 1014, 1071]
```

2026-12-18 189 → 2026-12-24 1,071（+882）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c80e6fb1947` · [字段定义](../../DATASET.md)*
