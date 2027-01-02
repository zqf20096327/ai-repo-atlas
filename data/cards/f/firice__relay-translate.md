# firice/relay-translate

⭐ 51 · JavaScript · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/firice/relay-translate) · 个人维护 · 中文 README

**免费聚合翻译接口，兼容 OpenAI/DeepL 协议供客户端直用**

翻译聚合 API 服务：聚合多家上游免费翻译通道，自动在几路引擎间切换，对外同时暴露 OpenAI 协议与 DeepLX/DeepL 协议接口。提供 Docker Compose 部署或 Node.js 20+ 直接运行，默认端口 3100；支持多渠道结果对比页面、模型列表查询（GET /v1/models）与访问令牌（ACCESS_TOKEN）。声明不记录原文与访问者 IP，无 SLA，仅供个人学习自用；许可证为 MITNC-1.1，不属于 OSI 开源许可证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同时提供 OpenAI 协议与 DeepLX/DeepL 协议接口
- 多路引擎自动切换与页内多渠道结果对比
- Docker Compose 一键部署，或 Node.js 20+ 直接运行
- 支持 ACCESS_TOKEN 访问控制与默认目标语言配置

## 适用场景

- 给沉浸式翻译或陪读蛙填一个免 Key 的翻译接口
- 在 NextChat/LobeChat 里把翻译当 OpenAI 兼容服务用
- 自部署一个不记录原文和 IP 的个人翻译 API

## 场景标签

 · 领域:翻译/协议转换服务

## 证据(README 行号)

> L13: 不用申请 Key 的翻译接口。几路引擎自动切换，同时支持 **OpenAI 协议** 和 **DeepLX / DeepL 协议**，陪读蛙、沉浸式翻译、Pot 填上地址就能用。
> L20: docker compose up -d

## 星数曲线

```mermaid
xychart-beta
    title "firice/relay-translate 星数(近 13 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 23 --> 53
    line [26, 25, 27, 31, 35, 38, 41, 44, 46, 49, 50, 51, 51]
```

2026-12-04 26 → 2027-01-02 51（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `764c84ab9f88` · [字段定义](../../DATASET.md)*
