# mischasigtermans/laravel-toon

⭐ 149 · PHP · MIT · 推送 2026-12-03 · [GitHub](https://github.com/mischasigtermans/laravel-toon) · [官网](https://mischa.sigtermans.me/project/laravel-toon) · 个人维护

**给 Laravel 开发者把数据编码为省 token 的 TOON 格式发给 LLM**

一个将 TOON 数据编码格式引入 Laravel 的 PHP 包：把要发给 LLM 或 MCP 客户端的 JSON 编码为行数更少的 TOON 文本（表格式对象数组字段名只写一次），并支持解码还原。实现 TOON v4.1 规范并通过其官方测试套件，提供 encode/decode/diff/only 方法、toToon() 集合与模型辅助方法，以及缩进、分隔符、省略键、截断等配置项。要求 PHP 8.2 与 Laravel 12 或 13，以 MIT 许可发布。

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

- 实现 TOON v4.1 规范并通过官方测试套件
- 提供 toon_encode/toon_decode 辅助函数与 Collections、Eloquent 模型的 toToon() 方法
- diff 方法测量 JSON 与 TOON 的字符节省比例
- 可从 MCP 工具或路由以 text/toon 内容类型返回编码结果

## 适用场景

- 把数据库记录编码为 TOON 后发给 LLM 以减少 token
- 在 MCP 工具返回值中使用 TOON 格式
- 对 Eloquent 模型集合做键别名、截断等定制编码

## 场景标签

 · 领域:LLM 基础设施/数据编码

## 证据(README 行号)

> L6: Laravel TOON brings TOON to Laravel. TOON encodes JSON in about half the tokens, for data you send to an LLM. The pa
> L12: Requires PHP 8.2 and Laravel 12 or 13.

## 星数曲线

```mermaid
xychart-beta
    title "mischasigtermans/laravel-toon 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-12", "2026-12-22", "2026-12-24"]
    y-axis "stars" 147 --> 151
    line [148, 149, 150, 149, 149]
```

2026-11-25 148 → 2026-12-24 149（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `cf4199597027` · [字段定义](../../DATASET.md)*
