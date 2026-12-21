# sebastienrousseau/static-site-generator

⭐ 61 · Rust · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/sebastienrousseau/static-site-generator) · [官网](https://docs.static-site-generator.com/) · 个人维护

**给站点开发者提供内置可访问性校验与本地 LLM 内容管线的 Rust 静态站点生成器**

用 Rust 编写的静态站点生成器：读取 Markdown/YAML frontmatter 与 MiniJinja 模板，编译为带 SEO 元数据的 HTML，32 插件管线处理 i18n、全文搜索、图片优化、CSP/SRI、RSS/sitemap、CycloneDX SBOM 等。其差异化机制是把 WCAG 2.2 AA 校验、15 门审计等检查放入每次构建而非 CI 阶段，无障碍违规默认仅报告、可经 STRICT_A11Y 设为构建失败。AI 部分为可选能力：通过本地 LLM（Ollama）运行 --ai-fix 管线审计并修复内容可读性、生成 alt 文本与 JSON-LD。支持增量构建、10 万页级有界内存批编译、WebAssembly/Edge 运行时目标，需 Rust 1.89+ 从源码构建或使用预编译二进制。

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

- WCAG 2.2 AA 校验与 15 门审计在 ssg build 内执行，输出 accessibility-report.json 等报告
- --ai-fix 经本地 Ollama 生成内容可读性修复并产出 JSON 报告，支持 dry-run
- 增量构建（FNV-1a 内容指纹+依赖图）与 10 万页有界内存批编译
- 编译到 wasm32，提供 Cloudflare Workers / Vercel Edge 适配器与 ISR

## 适用场景

- 构建需要每次构建即校验无障碍合规的多语言站点
- 内网/离线环境下用本地 LLM 批量修复内容可读性与生成元数据
- 把 Markdown 内容部署到 Cloudflare Workers / Vercel Edge 运行时
- 需要生成 SBOM 与供应链审计 attest 的企业站点流水线

## 场景标签

 · 领域:Web 开发/站点构建工具

## 证据(README 行号)

> L72: SSG generates static websites from Markdown content, YAML frontmatter, and `MiniJinja` templates. It compiles every
> L169: |**AI Pipeline**|Agentic LLM pipeline (`--ai-fix`): audit content readability, diagnose failing files, generate fi

## 星数曲线

```mermaid
xychart-beta
    title "sebastienrousseau/static-site-generator 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 60 --> 62
    line [61, 61]
```

2026-11-22 61 → 2026-12-21 61（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `8b5be64782a9` · [字段定义](../../DATASET.md)*
