# yamadashy/repomix

⭐ 30,248 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/yamadashy/repomix) · [官网](https://repomix.com) · 个人维护

**把整个代码仓库打包成单个 AI 友好文件的开发者工具**

Repomix 将整个仓库合并为一个 AI 可读格式的文件，用于将代码库交给 LLM 处理。提供 npm CLI 与 repomix.com 网页、Chrome/Firefox 浏览器扩展、社区维护的 VSCode 扩展四种使用途径。支持 XML/Markdown/JSON/纯文本输出格式、逐文件与整库 token 计数、--compress 选项用 Tree-sitter 抽取关键代码元素以减少 token、遵循 .gitignore 等忽略规则，并内置 Secretlint 检测凭据格式文件并从输出中排除。支持 --remote 打包远程仓库与 --stdin 管道输入文件列表。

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

- 一条命令将仓库打包为单文件，支持 XML/Markdown/JSON/纯文本格式
- 逐文件与整库 token 计数，用于评估 LLM 上下文限制
- --compress 基于 Tree-sitter 抽取关键代码元素降低 token 量
- 集成 Secretlint 检测并排除含凭据的文件，遵循 .gitignore/.repomixignore

## 适用场景

- 把代码库打包后交给 AI 做代码评审与重构建议
- 基于打包文件让 AI 生成项目文档或单元测试
- 远程打包 GitHub 仓库以供 AI 工具分析
- 通过压缩输出适配 LLM 的上下文窗口限制

## 场景标签

 · 领域:开发者工具/AI 辅助编程

## 证据(README 行号)

> L41: 📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file.
> L66: - **AI-Optimized**: Formats your codebase in a way that's easy for AI to understand and process.
> L93: That's it! Repomix will generate a `repomix-output.xml` file in your current directory, containing your entire

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/repomix 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 29502 --> 30315
    line [29569, 29592, 29618, 29631, 29667, 29720, 29774, 29819, 29838, 29862, 29889, 29917, 29942, 29988, 30006, 30014, 30038, 30058, 30073, 30087, 30106, 30131, 30150, 30174, 30215, 30225, 30248]
```

2026-12-03 29,569 → 2027-01-01 30,248（+679）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `ab02dfce00b1` · [字段定义](../../DATASET.md)*
