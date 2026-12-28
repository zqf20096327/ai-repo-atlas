# mischasigtermans/laravel-toon

⭐ 149 · PHP · MIT · 推送 2026-12-25 · [GitHub](https://github.com/mischasigtermans/laravel-toon) · [官网](https://mischa.sigtermans.me/project/laravel-toon) · 个人维护

**给 Laravel 开发者把数据编码为 TOON 格式以省 token 发给 LLM**

Laravel 包，将列表型数据编码为 TOON 表格式文本，README 称其比 compact JSON 少约三分之一的字节，供发送给 LLM 或 MCP 客户端时降低 token 消耗。实现 TOON v4.4 规范并通过其官方测试套件，提供 Toon 门面、toon_encode/toon_decode 助手与 Eloquent 模型的 toToon() 方法，支持 diff 统计节省、only 选键、配置缩进/分隔符/省略规则等，解码支持严格与非严格模式。要求 PHP 8.2 与 Laravel 12/13。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 TOON v4.4 规范并通过官方测试套件
- 提供 encode/decode、diff 节省统计、only 选键编码
- 支持 Eloquent 集合 toToon() 与 MCP 工具/路由响应输出
- 配置覆盖分隔符、键别名、日期格式、截断与数值精度

## 适用场景

- 把数据库记录以更少 token 发送给 LLM
- 在 MCP 工具中返回 TOON 格式响应
- 评估 TOON 与 JSON 的字节/token 节省比例

## 场景标签

 · 领域:LLM 开发工具/数据编码

## 证据(README 行号)

> L6: Laravel TOON brings TOON to Laravel. TOON writes lists of records as tables, which take about a third fewer tokens t
> L15: composer require mischasigtermans/laravel-toon

## 星数曲线

```mermaid
xychart-beta
    title "mischasigtermans/laravel-toon 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-12", "2026-12-22", "2026-12-28"]
    y-axis "stars" 148 --> 151
    line [149, 150, 149, 149]
```

2026-11-29 149 → 2026-12-28 149（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `a1c8ab22c5f6` · [字段定义](../../DATASET.md)*
