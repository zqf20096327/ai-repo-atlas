# modelgo/dsh-modelgo-provider

⭐ 1,572 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**DSH 插件：填一个 ModelGo Key 即可在其模型选择器使用 100+ 模型**

DeepSeek Harness（DSH）的模型提供插件：安装后在 DSH 模型选择器中新增 ModelGo 分组，用户只需配置一个 API Key 即可调用其聚合的对话模型。提供密钥验证、连接状态显示、余额额度查看、按场景的模型推荐、用量统计与费用估算、高峰时段提示、图像生成与语音通话入口、连接自检等界面功能。数据仅在本机处理，无统计上报。支持桌面版、TUI 和 headless 三种 profile 安装，需要 DSH 0.2.1–0.4.x 与 Node.js 24.x/26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一个 Key 在 DSH 模型选择器接入 ModelGo 聚合的多家模型
- 会话洞察按服务商、模型、项目展示本机用量与费用差额
- 场景推荐为写代码、问答、长文档各推荐最多三个模型
- 连接自检逐项检查网络、Key 和模型

## 适用场景

- 在 DSH 里用单个 Key 切换多家上游模型
- 查看本地会话的 Token 用量与费用估算
- 高峰加价时寻找此刻更便宜的替代模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: DeepSeek Harness（DSH）的模型插件：填一个 ModelGo Key，就能在 DSH 里用 ModelGo 的模型。
> L87: - 对话请求发往 ModelGo（默认 `https://api.modelgo.ai`），带上你的 Key、对话内容和插件与 DSH 的版本号，再由 ModelGo 转给上游模型。

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 11 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 1728
    line [5, 425, 616, 754, 787, 930, 1077, 1212, 1340, 1474, 1572]
```

2026-12-18 5 → 2026-12-31 1,572（+1,567）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3792432b49b4` · [字段定义](../../DATASET.md)*
