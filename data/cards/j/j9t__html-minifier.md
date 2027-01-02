# j9t/html-minifier

⭐ 18 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/j9t/html-minifier) · [官网](https://htmlminifier.org/) · 个人维护

**面向前端开发者的可配置 HTML/CSS/JS/SVG 页面压缩工具**

JavaScript 编写的 HTML 压缩器，同时处理文档内 CSS、JavaScript 与 SVG 的压缩。提供 CLI 与 Node.js API 两种使用方式，支持单文件、目录批量（多 worker 线程）、原地 --zero 模式、配置向导与 JSON/JS 配置文件，内置 conservative 与 comprehensive 两个预设，并可将 LLM token 节省量（按 OpenAI o200k_base）加入统计。ESM-only，要求 Node.js ≥22.13。原作 Juriy “kangax” Zaytsev，5 起由 Jens Oliver Meiert 维护。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 Node.js API 双入口，支持多 worker 线程批量处理
- --zero 零配置原地压缩目录内 HTML，含 --dry 预览
- conservative/comprehensive 预设与 JSON/JS 配置文件、JSON Schema 编辑器支持
- --tokens 按 o200k_base 报告 LLM token 节省量

## 适用场景

- 构建流程中压缩 HTML 页面与模板产物
- 零配置一键压缩现有站点目录
- 为接入 LLM 的页面内容减少 token 消耗

## 场景标签

 · 领域:前端/网页优化

## 证据(README 行号)

> L5: Your web page optimization precision tool: HTML Minifier (HM) is a **highly effective, super-configurable, well-test
> L53: |`--tokens`, `-t`|Add LLM token savings (as per OpenAI’s `o200k_base`) to the statistics reported|`npx html-minifie
> L21: HTML Minifier is ESM-only and requires Node.js ≥22.13.

## 星数曲线

```mermaid
xychart-beta
    title "j9t/html-minifier 星数(近 7 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-21", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 19
    line [11, 12, 13, 15, 17, 18, 18]
```

2026-12-04 11 → 2027-01-02 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `ebdf84e4ae22` · [字段定义](../../DATASET.md)*
