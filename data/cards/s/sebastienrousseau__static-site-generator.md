# sebastienrousseau/static-site-generator

⭐ 61 · Rust · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/sebastienrousseau/static-site-generator) · [官网](https://docs.static-site-generator.com/) · 个人维护

**面向 Rust 开发者的静态站点生成器，内置可访问性校验与本地 LLM 内容流水线**

用 Rust 编写的静态站点生成器：读取 Markdown 内容、YAML frontmatter 与 MiniJinja 模板，经 32 个插件流水线输出含 SEO 元数据、WCAG 2.2 AA 校验、多语言可读性评分与 feed 的静态 HTML。安全机制包括构建期 CSP 提取与 SRI 哈希、零 unsafe 代码、每次构建生成 CycloneDX SBOM。AI 部分为可选的 agentic 流水线：通过本地 LLM（Ollama）审计、诊断并修复内容可读性，自动生成 alt 文本与 JSON-LD。支持 100K+ 页的有界内存批量编译、28 语言 i18n、增量构建与 Cloudflare Workers/Vercel Edge 部署适配。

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

- 构建期 WCAG 2.2 AA 校验与 axe-core CI 门禁，含 15 项审计门
- 本地 LLM（Ollama）驱动的 --ai-fix 可读性审计/修复流水线
- CSP/SRI 自动提取、零 unsafe 代码、CycloneDX SBOM 供应链机制
- 有界内存批量编译支持 100K+ 页面，28 语言 i18n

## 适用场景

- 用 Markdown 构建对可访问性合规有要求的多语言网站
- 在本地用 LLM 批量改进站点内容的可读性与元数据
- 构建十万页级别的大型静态站点并部署到 Edge 运行时

## 场景标签

 · 领域:Web 开发/构建工具

## 证据(README 行号)

> L71: SSG generates static websites from Markdown content, YAML frontmatter, and `MiniJinja` templates. It compiles every
> L74: - **Agentic AI pipeline** -- audit, diagnose, fix, and verify content readability via local LLM
> L169: |**AI Pipeline**|Agentic LLM pipeline (`--ai-fix`): audit content readability, diagnose failing files, generate fi

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/static-site-generator 星数(近 4 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-16", "2026-12-04"]
    y-axis "stars" 57 --> 62
    line [58, 60, 61, 61]
```

2026-11-01 58 → 2026-12-04 61（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `3c871d4b2a81` · [字段定义](../../DATASET.md)*
