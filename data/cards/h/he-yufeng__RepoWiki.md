# he-yufeng/RepoWiki

⭐ 332 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/he-yufeng/RepoWiki) · [官网](https://pypi.org/project/repowiki/) · 个人维护 · 中文 README

**为任意代码库生成 wiki 文档的开源 DeepWiki 替代 CLI**

以 Python CLI 与 Web UI 两种形式提供的代码库文档生成工具：扫描仓库后构建导入图并用 PageRank 排序文件重要性，将文件树与关键文件分 4 个结构化 pass 发送给 LLM 生成项目总览、模块文档、架构图与阅读路径，结果缓存于 SQLite 并可导出 Markdown/JSON/HTML/GitHub Pages。另含不依赖 LLM 的静态分析套件（代码审计、类型覆盖、秘密扫描等）与带行号引用的问答 chat。通过 litellm 支持 100+ 模型提供商，本地仓库可用，依赖 Python + SQLite。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 扫描→导入图→PageRank 排序→LLM 四遍生成→缓存→导出的文档流水线
- 本地静态分析无需 LLM：导入环、死代码、耦合度、秘密与危险调用审计等
- 带行号引用的 grounded Q&A（repowiki chat）与多格式导出
- 经 litellm 接入 100+ 模型，支持任意 OpenAI 兼容端点

## 适用场景

- 快速为新接手或陌生的代码库生成结构化 wiki 与阅读路径
- 在 CI 中跑类型覆盖、TODO、异常处理、硬编码秘密等代码审计
- 对代码库进行带出处引用的问答式理解
- 将生成的文档站点部署到 GitHub Pages 供团队查阅

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L1: RepoWiki — generate wiki docs for any codebase
> L92: 3. **Analyze** — Send file tree + key files to LLM in 4 structured passes (overview, modules, architecture, reading
> L57: Detects Python, JavaScript, TypeScript, Go, Rust, Java, Kotlin, C/C++, C#, Ruby, PHP, Swift, and 30+ more. Any of l

## 星数曲线

```mermaid
xychart-beta
    title "he-yufeng/RepoWiki 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 317 --> 332
    line [319, 318, 319, 320, 321, 322, 323, 325, 324, 325, 326, 327, 328, 329, 330, 331, 331]
```

2026-12-04 319 → 2027-01-02 331（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `6830be0afc43` · [字段定义](../../DATASET.md)*
