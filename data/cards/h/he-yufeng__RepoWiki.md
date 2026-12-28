# he-yufeng/RepoWiki

⭐ 329 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的命令行与 Web 工具**

一个从终端或浏览器为任意代码库生成结构化 wiki 文档的工具：扫描目录并过滤二进制与敏感文件，跨 6 种语言解析 import 构建 PageRank 排序的文件图，分 4 个结构化步骤将文件树与关键文件交给 LLM 生成概览、模块文档、架构图与阅读路径，结果缓存于 SQLite 并可导出 Markdown/JSON/HTML/GitHub Pages。另提供带行号引用的问答 CLI 与纯本地静态分析（调用图、复杂度、死代码等，不依赖 LLM）。支持 40+ 语言检测，通过 litellm 接入任意提供商。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- pip 安装后 `repowiki scan . --site` 即可生成站点，支持本地仓库
- 静态分析（调用图/复杂度/死代码/依赖检查等）不调用 LLM
- LLM 部分经 litellm 支持任意 OpenAI 兼容端点与 100+ 提供商
- 默认跳过 .env、SSH 私钥等本地敏感文件，并遵循 .gitignore

## 适用场景

- 快速为陌生开源仓库生成带阅读路径的 wiki 文档
- 在终端对代码库进行带行号引用的问答
- CI 中用 `repowiki annotations --check` 检查类型注解覆盖率
- 离线做代码库热点、耦合与死代码分析

## 场景标签

 · 领域:开发者工具/代码文档

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L51: Detects Python, JavaScript, TypeScript, Go, Rust, Java, Kotlin, C/C++, C#, Ruby, PHP, Swift, and 30+ more. Any of l
> L86: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, reading

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 19 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28"]
    y-axis "stars" 311 --> 330
    line [312, 314, 315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 329, 329]
```

2026-11-29 312 → 2026-12-28 329（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `1f31a7a174dd` · [字段定义](../../DATASET.md)*
