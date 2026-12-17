# pscly/a-api

⭐ 14 · JavaScript · GPL-3.0 · 推送 2026-12-13 · [GitHub](https://github.com/pscly/a-api) · 个人维护 · 中文 README

**把 New API 中转站接入 DSH 的网关插件：登录即建令牌同步模型**

一个运行在 DeepSeek Harness（DSH）宿主上的插件，面向使用 New API 类 OpenAI 兼容中转站的用户。核心机制：用站点账号密码登录一次后自动签发并验证真实可用令牌（处理 v1.0.0 起的掩码令牌，从专有接口取明文）、从 /api/pricing 拉取模型价格与上下文窗口、按站点货币显示额度，并提供模型开关置顶、14 天用量图表、充值入口与七项链路诊断。要求 New API 服务端 ≥v1.0.0、DSH 0.2.x、Node ≥22。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 登录一次即自动建令牌、同步模型目录与单价
- 从站点 /api/pricing 推出价格、上下文窗口与识图/思考标记
- 额度按站点货币显示，控制台含用量图表与七项诊断
- 令牌存 DSH 凭据库（0600）按 profile 隔离，密码不落盘

## 适用场景

- 为 DSH 接入 New API 中转站并自动维护令牌与模型列表
- 在面板里查看中转站额度、用量与充值入口
- 排查中转站为什么连不上：七项自检加真实连通性探测

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L8: 把任意 OpenAI 兼容中转站变成 **DeepSeek Harness 的原生模型入口**。
> L26: ## 装
> L74: |New API 服务端|**v1.0.0 及以上**（控制面用 Bearer JWT + 刷新 cookie）。更早的 cookie + `New-Api-User` 版本不支持|

## 星数曲线

```mermaid
xychart-beta
    title "pscly/a-api 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17"]
    y-axis "stars" 6 --> 15
    line [7, 11, 13, 14]
```

2026-12-14 7 → 2026-12-17 14（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `4e5cf5ada76c` · [字段定义](../../DATASET.md)*
