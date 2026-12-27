# yamadashy/repomix

⭐ 30,174 · TypeScript · MIT · 推送 2026-12-27 · [GitHub](https://github.com/yamadashy/repomix) · [官网](https://repomix.com) · 个人维护

**把整个仓库打包成单个 AI 友好文件的开发者 CLI 工具**

Repomix 是一个命令行工具，将整个代码库打包为一个文件，供粘贴给 LLM 或其他 AI 工具使用。机制包括：按 .gitignore/.repomixignore 过滤文件、Secretlint 检测并剔除凭据文件、Tree-sitter 压缩（--compress）提取关键代码结构以降低 token 数、统计每文件与全库 token 数。输出支持 XML（默认）、Markdown、JSON、纯文本四种格式，并可通过 --remote 打包远程仓库、--stdin 管道指定文件列表、--include-logs 附带 git 提交记录。提供 npm 安装、Docker 镜像、在线网站、Chrome/Firefox 扩展与 VSCode 扩展等使用途径。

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

- 一条命令打包整个仓库为单个 AI 友好文件，支持远程仓库与 stdin 文件列表
- Tree-sitter 代码压缩与逐文件 token 计数，适配 LLM 上下文限制
- Secretlint 凭据检测，自动剔除匹配已知凭据格式的文件
- 输出支持 XML/Markdown/JSON/纯文本四种格式，附面向 AI 的说明头部

## 适用场景

- 把整个代码库发给 AI 助手做代码审查与重构建议
- 让 AI 基于完整仓库生成文档或单元测试
- 在线网站输入 GitHub 仓库名快速打包查看输出

## 场景标签

 · 领域:开发者工具/LLM 辅助编码

## 证据(README 行号)

> L41: 📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file.
> L66: - **AI-Optimized**: Formats your codebase in a way that's easy for AI to understand and process.
> L233: Once you have generated the packed file, you can use it with Generative AI tools like ChatGPT, DeepSeek, Perplexit

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/repomix 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 29410 --> 30217
    line [29477, 29489, 29509, 29542, 29569, 29592, 29618, 29631, 29667, 29720, 29774, 29819, 29838, 29862, 29889, 29917, 29942, 29988, 30006, 30014, 30038, 30058, 30073, 30087, 30106, 30131, 30150]
```

2026-11-28 29,477 → 2026-12-27 30,150（+673）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `4730ace1ecac` · [字段定义](../../DATASET.md)*
