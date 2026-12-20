# bernardopg/AiOverviewControl

⭐ 41 · Shell · MIT · 推送 2026-12-14 · [GitHub](https://github.com/bernardopg/AiOverviewControl) · [官网](https://duxlabs.dev/plugins) · 组织维护 · 中文 README

**Dux Shell 插件：在桌面栏聚合查看多个 AI 提供商的用量与余额**

Dux Shell（原 DankMaterialShell）的状态栏插件，从本机读取 50+ AI 提供商的配额、余额、认证状态与本地使用数据，汇总为一个面板与栏内胶囊组件。机制上按提供商分四类数据源：配额百分比、预付余额、本地磁盘遥测（token/成本/模型七日图）、仅认证检查；提供一键探测本机已配置的提供商、阈值桌面通知、桌面钥匙串保存密钥。需 Dux Shell 2.0+，通过插件商店安装，默认登录依赖 bash/jq/curl 及 Codex、Claude、gh 等 CLI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 聚合 50+ 提供商的配额、余额与认证状态到单一面板
- 读取本地磁盘数据生成 token、成本与模型的七日遥测图表
- Detect providers 一键探测本机已有工具、登录与 API key
- 75/85/95% 阈值桌面通知与多语言界面（含简体中文）

## 适用场景

- 同时订阅多个 AI 服务时在桌面栏查看各家用量与额度
- 在本地会话里跟踪 Claude/Codex 等 agent 的 token 与成本
- 配额接近上限前收到桌面提醒

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L7: A Dux Shell (formerly DankMaterialShell) plugin that tracks
> L45: **📊 One dashboard, 50+ providers**
> L139: |**Local runtime**|Local models, sessions and live agents|Ollama, Vertex AI, Herdr|

## 星数曲线

```mermaid
xychart-beta
    title "bernardopg/AiOverviewControl 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-26", "2026-12-17", "2026-12-19", "2026-12-20"]
    y-axis "stars" 36 --> 42
    line [37, 39, 40, 41, 41]
```

2026-11-21 37 → 2026-12-20 41（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `44c04e932679` · [字段定义](../../DATASET.md)*
