# yamadashy/repomix

⭐ 30,006 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/yamadashy/repomix) · [官网](https://repomix.com) · 个人维护

**把整个代码仓库打包为单个 AI 友好文件的工具**

Repomix 是一个命令行工具，将整个仓库打包成一个 AI 友好的单文件（默认 XML，另支持 Markdown/JSON/纯文本），供用户粘贴到 LLM 工具中使用。提供 token 计数、Tree-sitter 代码压缩、.gitignore 感知、Secretlint 凭据检测过滤、git 日志纳入、远程仓库打包与 --stdin 文件列表输入等功能。可通过 npm/npx、Docker、repomix.com 网站、Chrome/Firefox 浏览器扩展及社区 VSCode 扩展使用。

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

- 一键打包仓库为 XML/Markdown/JSON/纯文本单文件
- Token 计数与 Tree-sitter 代码压缩降低上下文占用
- 遵守 .gitignore/.repomixignore 并用 Secretlint 过滤凭据文件
- 支持远程仓库打包与 git 日志纳入

## 适用场景

- 把代码库发给 ChatGPT/Claude 做代码审查与重构建议
- 基于整库内容生成项目文档或测试用例
- 评估代码库质量与架构概览

## 场景标签

 · 领域:开发者工具/LLM 辅助编程

## 证据(README 行号)

> L39: 📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file.
> L64: - **AI-Optimized**: Formats your codebase in a way that's easy for AI to understand and process.
> L91: That's it! Repomix will generate a `repomix-output.xml` file in your current directory, containing your entire

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/repomix 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 29277 --> 30072
    line [29343, 29355, 29369, 29385, 29403, 29436, 29455, 29477, 29489, 29509, 29542, 29569, 29592, 29618, 29631, 29667, 29720, 29774, 29819, 29838, 29862, 29889, 29917, 29942, 29988, 30006]
```

2026-11-20 29,343 → 2026-12-19 30,006（+663）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ae0182c685f2` · [字段定义](../../DATASET.md)*
