# modelgo/dsh-modelgo-provider

⭐ 1,077 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**DSH 插件：填一个 ModelGo Key 即用其 100+ 对话模型**

DeepSeek Harness（DSH）的模型插件，作用是把 ModelGo 聚合网关接入 DSH 的模型选择器：用户填入 mgk_ 开头的 API 密钥并验证后，可在选择器的 ModelGo 分组里选用该 Key 可用的对话模型，无需重启。功能覆盖连接状态显示、余额与额度查询、本机用量统计与费用估算、场景化模型推荐（每场景至多三个）、模型显隐管理、图像生成（默认关闭）、连接自检与插件更新提示。密钥只存于 DSH 凭据库，用量记录仅存本机；费用按官网价估算而非实际账单。通过 npm 安装，要求 DSH 0.2.1–0.4.x。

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

- 在 DSH 模型选择器中新增 ModelGo 模型分组
- 洞察页统计本机所有 DSH 会话并估算换成 ModelGo 的差价
- 余额、预算明细、按天/模型/项目的用量汇总
- 高峰时段提示并列出更便宜的模型

## 适用场景

- 用一个 Key 在 DSH 里调用多家上游的对话模型
- 查看本机各会话的 Token 用量与费用估算
- 按编程、问答、长文档等场景筛选推荐模型
- 无界面脚本环境通过环境变量注入密钥

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: DeepSeek Harness（DSH）的模型插件：填一个 ModelGo Key，就能在 DSH 里用 ModelGo 的模型。
> L63: |🤖 **在 DSH 里用 ModelGo 的模型**|模型选择器里多一组 ModelGo，列出你的 Key 能用的对话模型。|
> L86: - 对话请求发往 ModelGo（默认 `https://api.modelgo.ai`），带上你的 Key、对话内容和插件与 DSH 的版本号，再由 ModelGo 转给上游模型。

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 7 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 0 --> 1184
    line [5, 425, 616, 754, 787, 930, 1077]
```

2026-12-18 5 → 2026-12-26 1,077（+1,072）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `9dc91ad76373` · [字段定义](../../DATASET.md)*
