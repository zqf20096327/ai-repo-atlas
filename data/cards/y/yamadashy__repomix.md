# yamadashy/repomix

⭐ 30,215 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/yamadashy/repomix) · [官网](https://repomix.com) · 个人维护

**把整个仓库打包成单个 AI 友好文件供 LLM 使用**

将代码库打包为单个 AI 友好格式文件的工具，输出支持 XML（默认）、Markdown、JSON、纯文本，附带文件级与全仓库 token 计数。内置 Secretlint 排除匹配已知凭证格式的文件，`--compress` 用 Tree-sitter 抽取关键代码元素降低 token 数。可通过 CLI（npx/npm 全局安装）、repomix.com 网页、Chrome/Firefox 浏览器扩展、社区 VSCode 扩展运行，支持打包远程仓库、stdin 文件列表、包含 git 日志，Docker 镜像可隔离运行。面向需将代码库交给 LLM 分析的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.3 天,年发版 20,78 位贡献者
- 涨星:近 1 天 **+17**(自 20261016 起算)
- 安装:npm 包 `repomix` 月下载 411,572
- 平台:WINDOWS / MACOS / LINUX · 协议:OPENAI-API / MCP

## 能力要点

- 单命令打包整个仓库为 XML/Markdown/JSON/纯文本文件
- 文件级与全仓库 token 计数，Tree-sitter 代码压缩选项
- Secretlint 凭证格式检测并从输出中排除
- 支持远程仓库打包、stdin 文件列表与 git 日志包含

## 适用场景

- 把代码库打包后交给 ChatGPT/Claude 做代码审查与重构建议
- 基于全仓库上下文生成文档或测试用例
- 在浏览器中直接打包 GitHub 仓库获取 AI 可读文件

## 场景标签

 · 领域:开发者工具/AI 辅助编程

## 证据(README 行号)

> L41: 📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file.
> L66: - **AI-Optimized**: Formats your codebase in a way that's easy for AI to understand and process.
> L233: Once you have generated the packed file, you can use it with Generative AI tools like ChatGPT, DeepSeek, Perplexit

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/repomix 星数(近 27 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 29439 --> 30285
    line [29509, 29542, 29569, 29592, 29618, 29631, 29667, 29720, 29774, 29819, 29838, 29862, 29889, 29917, 29942, 29988, 30006, 30014, 30038, 30058, 30073, 30087, 30106, 30131, 30150, 30174, 30215]
```

2026-12-01 29,509 → 2026-12-30 30,215（+706）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `c1fb4ef5d271` · [字段定义](../../DATASET.md)*
