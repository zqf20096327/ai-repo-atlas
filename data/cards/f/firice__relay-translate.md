# firice/relay-translate

⭐ 35 · JavaScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/firice/relay-translate) · 个人维护 · 中文 README

**个人自用的免费翻译聚合接口，兼容 OpenAI/DeepLX/DeepL 协议**

提供翻译聚合服务的接口层：聚合多家公开免费翻译通道，自动在多路引擎间切换，同时暴露 OpenAI 兼容协议与 DeepLX/DeepL 协议端点。通过 Docker Compose 一条命令部署（默认端口 3100），或用 Node.js 20+ 直接运行；可选配置访问令牌、默认目标语言与端口。支持纯文本、HTML 标签、长段落翻译，页面提供多渠道结果对比与模型列表查询。README 声明无 SLA、不记录原文与 IP、仅供个人学习自用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 OpenAI、DeepLX、DeepL 三种协议的翻译接口
- 多路免费引擎自动切换，无需申请 Key
- Docker Compose 一键部署，或 Node.js 20+ 直接运行
- 页面提供多引擎结果对比功能

## 适用场景

- 给陪读蛙、沉浸式翻译填一个地址即用的翻译后端
- 让 Pot、Bob、NextChat、LobeChat 等客户端接入翻译服务
- 本地部署不记录原文与 IP 的自用翻译接口

## 场景标签

 · 领域:翻译/工具

## 证据(README 行号)

> L13: 不用申请 Key 的翻译接口。几路引擎自动切换，同时支持 **OpenAI 协议** 和 **DeepLX / DeepL 协议**，陪读蛙、沉浸式翻译、Pot 填上地址就能用。
> L33: 不想用 Docker，装好 Node.js 20+ 跑 `node server.js` 也行。

## 星数曲线

```mermaid
xychart-beta
    title "firice/relay-translate 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-17"]
    y-axis "stars" 15 --> 36
    line [16, 26, 25, 27, 31, 35, 35]
```

2026-12-03 16 → 2026-12-17 35（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `a30b2074df26` · [字段定义](../../DATASET.md)*
