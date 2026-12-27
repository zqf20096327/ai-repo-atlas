# j9t/html-minifier

⭐ 17 · JavaScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/j9t/html-minifier) · [官网](https://htmlminifier.org/) · 个人维护

**面向前端开发者的可配置 HTML/CSS/JS/SVG 压缩工具**

JavaScript 编写的 HTML 压缩器，支持内联 CSS、JavaScript 与 SVG 的一并压缩，以 CLI（npx）与 Node.js 库两种方式使用。提供 conservative/comprehensive 预设、JSON 或 JS 模块配置文件、配置向导、多线程批处理、--dry 预览与 --tokens 统计（按 OpenAI o200k_base 估算 LLM token 节省）。ESM-only，要求 Node.js ≥22.13；由原作者是 kangax，5 版起由 Jens Oliver Meiert 维护。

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

- CLI 与 Node.js API 双形态，支持 npx 零安装使用
- 内置 conservative/comprehensive 预设与配置向导（--zero/--setup）
- 压缩 HTML 时一并处理内联 CSS、JavaScript 与 SVG
- --tokens 按 o200k_base 统计 LLM token 节省量

## 适用场景

- 上线前压缩站点 HTML 以减小文件体积
- 批量压缩目录下所有 HTML 文件并查看统计
- 按项目需求自定义压缩规则配置文件

## 场景标签

 · 领域:Web 开发/前端优化

## 证据(README 行号)

> L5: Your web page optimization precision tool: HTML Minifier (HM) is a **highly effective, super-configurable, well-test
> L53: |`--tokens`, `-t`|Add LLM token savings (as per OpenAI’s `o200k_base`) to the statistics reported|`npx html-minifie
> L21: HTML Minifier is ESM-only and requires Node.js ≥22.13.

## 星数曲线

```mermaid
xychart-beta
    title "j9t/html-minifier 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-21", "2026-12-27"]
    y-axis "stars" 10 --> 18
    line [11, 12, 13, 15, 17, 17]
```

2026-11-28 11 → 2026-12-27 17（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `50a8b9d4337e` · [字段定义](../../DATASET.md)*
