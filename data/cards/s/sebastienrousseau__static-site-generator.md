# sebastienrousseau/static-site-generator

⭐ 61 · Rust · Apache-2.0 · 推送 2026-12-05 · [GitHub](https://github.com/sebastienrousseau/static-site-generator) · [官网](https://docs.static-site-generator.com/) · 个人维护

**面向开发者的 Rust 静态站点生成器，构建时内置可访问性与安全检查**

用 Rust 编写的静态站点生成器，从 Markdown、YAML frontmatter 与 MiniJinja 模板生成静态 HTML，经 32 插件流水线处理 SEO、i18n、搜索、图片与 CSP/SRI。核心特点是把 WCAG 2.2 AA 校验、15 项审计门等检查放入每次构建而非 CI 阶段。另含基于本地 LLM（Ollama）的 agentic 可读性修复流水线（--ai-fix）。无预置 async 运行时（tokio-free），用 Rayon 并行；提供预编译二进制，从源码构建需 Rust 1.89+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WCAG 2.2 AA 校验与 15 项审计门在每次构建时执行
- --ai-fix 经本地 Ollama 审计、诊断并修复内容可读性
- 有界内存批处理编译支持 100K+ 页面站点
- 编译到 wasm32，提供 Cloudflare Workers/Vercel Edge 适配器

## 适用场景

- 从 Markdown 构建多语言静态网站并输出可访问性报告
- 在构建阶段拦截违反 WCAG 或 CSP 的页面
- 用本地 LLM 自动生成替代文本与 meta 描述

## 场景标签

 · 领域:Web 开发/静态站点生成

## 证据(README 行号)

> L5:  AI-augmented, accessibility-first static site generator built in Rust.
> L75: - **Agentic AI pipeline** -- audit, diagnose, fix, and verify content readability via local LLM
> L170: |**AI Pipeline**|Agentic LLM pipeline (`--ai-fix`): audit content readability, diagnose failing files, generate fi

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/static-site-generator 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-16", "2026-12-07"]
    y-axis "stars" 57 --> 62
    line [58, 60, 61, 61]
```

2026-11-07 58 → 2026-12-07 61（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `129a67e8907e` · [字段定义](../../DATASET.md)*
