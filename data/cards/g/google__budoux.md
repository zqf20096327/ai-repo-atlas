# google/budoux

⭐ 1,827 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/google/budoux) · [官网](https://google.github.io/budoux/) · 个人维护

**为网页排版提供小型 ML 日文/中文/泰语断句的库**

BudouX 是一个基于机器学习的换行整理工具，前身是 Budou。它内置独立的分词引擎，将 CJK 语句切分为词组并用不可断行标记包裹 HTML，以控制网页排版中的换行位置。模型仅约 15 KB，可在客户端 JavaScript 中运行；提供 Python/JavaScript/Java 模块与 CLI，支持 HTML 输入，并允许用户用训练脚本为任意语言构建自定义模型。README 说明不进行 HTML 消毒，需自行配合 sanitizer 使用，且非 Google 官方支持产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 独立运行，无第三方分词服务依赖，含模型仅约 15 KB
- 提供 Python、JavaScript、Java 三种语言模块及 CLI
- 预置日语、简体中文、繁体中文、泰语模型
- 支持用训练脚本为任意语言构建自定义模型

## 适用场景

- 网页中日韩泰文本的自动断行排版
- 在客户端 JavaScript 中集成轻量分句能力
- 为其他语言训练自定义断句模型

## 场景标签

 · 领域:自然语言处理/Web 排版

## 证据(README 行号)

> L203: BudouX uses the LogitBoost algorithm
> L62: You can get a list of phrases by feeding a sentence to the parser.

## 星数曲线

```mermaid
xychart-beta
    title "google/budoux 星数(近 16 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 1810 --> 1828
    line [1811, 1812, 1814, 1815, 1814, 1813, 1812, 1813, 1814, 1816, 1817, 1818, 1819, 1822, 1827, 1827]
```

2026-11-29 1,811 → 2026-12-28 1,827（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `98a14f7a882c` · [字段定义](../../DATASET.md)*
