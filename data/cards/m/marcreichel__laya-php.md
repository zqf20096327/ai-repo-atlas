# marcreichel/laya-php

⭐ 118 · PHP · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/marcreichel/laya-php) · [官网](https://packagist.org/packages/marcreichel/laya-php) · 个人维护

**PHP/Laravel SDK：自托管文本分类决策，无需 LLM API 计费**

面向 PHP 开发者的 SDK，连接 Laya 多语言决策引擎（经 laya-serve HTTP 服务），对文本回答类型化问题（choice/score/yes-no），输出 enum/int/bool 及校准置信度，覆盖 100+ 语言。提供 Laravel 集成：服务容器单例、Eloquent AsDecision JSON cast、laya:try/laya:eval/laya:health Artisan 命令、Decides 验证规则与测试 fake。兼容 TypeSafe Jev API 的 /v1/systemone 协议，也可对接 sys1 等服务器。需 PHP 8.4+ 与 PSR-18 HTTP 客户端；文本不经外部基础设施，按自托管部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 类型化决策：readonly 类 + enum 定义问题，返回带置信度的实例
- 支持 minConfidence 弃答门槛与分桶阈值校准
- Laravel 集成：AsDecision cast、Decides 验证规则、artisan 命令与测试 fake
- 按语言路由 english/multilingual/vega 检查点，route() 可预查路由

## 适用场景

- 工单自动分派部门并标记流失风险
- 低置信度样本转人工审核
- 将分类结果存入 JSON 列并在 Laravel 中校验请求

## 场景标签

 · 领域:自然语言处理/文本分类

## 证据(README 行号)

> L11: **Classify text in PHP without paying for an LLM API.** Route support tickets, spot churn risk and score urgency, i
> L27: Under the hood this is an SDK for Laya, a multilingual decision engine that answers typed questions (`choice`, `sco
> L34: composer require marcreichel/laya-php

## 星数曲线

```mermaid
xychart-beta
    title "marcreichel/laya-php 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-24", "2026-12-27", "2027-01-01"]
    y-axis "stars" 115 --> 119
    line [116, 117, 118, 118]
```

2026-12-03 116 → 2027-01-01 118（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `942886a1d400` · [字段定义](../../DATASET.md)*
