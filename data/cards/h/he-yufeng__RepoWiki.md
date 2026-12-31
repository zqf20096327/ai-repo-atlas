# he-yufeng/RepoWiki

⭐ 330 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源命令行工具**

RepoWiki 通过扫描代码目录树、解析跨语言 import 图并用 PageRank 排序文件重要性，再将文件树与关键文件分 4 轮发给 LLM，生成含项目概览、模块文档、架构图与阅读路径的结构化 wiki。静态分析部分不依赖 LLM（热点、死代码、循环依赖、密钥审计等），结果缓存于 SQLite 并支持增量重扫。输出 Markdown/JSON/自包含 HTML/GitHub Pages，提供 CLI 与 Web UI 两种入口及带行号引用的问答。安装为 pip 单命令，配置模型经 litellm 别名接入多家服务。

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

- 扫描→建图→LLM 分析→SQLite 缓存→导出的五段式流水线
- 静态分析无需 LLM：热点、死代码、import 环、密钥审计等 20+ 项检查
- PageRank 阅读路径与全局符号索引
- 支持 litellm 的 100+ 提供商与任意 OpenAI 兼容端点

## 适用场景

- 接手陌生代码库时生成结构化阅读文档
- 在 CI 中检查类型注解覆盖率、TODO 与硬编码密钥
- 把私有仓库 wiki 发布到 GitHub Pages
- 终端内基于代码库做带引用的问答

## 场景标签

`文档问答` `代码审查` `AI 写作` · 领域:编码与开发

## 证据(README 行号)

> L10: **Open-source DeepWiki alternative** — generate comprehensive wiki documentation for any codebase from your termina
> L89: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, reading
> L54: Detects Python, JavaScript, TypeScript, Go, Rust, Java, Kotlin, C/C++, C#, Ruby, PHP, Swift, and 30+ more. Any of l

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 18 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2026-12-31"]
    y-axis "stars" 314 --> 331
    line [315, 318, 319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 329, 330, 330]
```

2026-12-02 315 → 2026-12-31 330（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4414f52258d2` · [字段定义](../../DATASET.md)*
