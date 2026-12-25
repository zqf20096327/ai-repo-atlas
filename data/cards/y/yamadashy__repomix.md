# yamadashy/repomix

⭐ 30,106 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/yamadashy/repomix) · [官网](https://repomix.com) · 个人维护

**把整个代码仓库打包成单个 AI 友好文件的开发者工具**

Repomix 以 CLI、网站、浏览器扩展和 VSCode 扩展形式提供，将仓库合并为单一输出文件，供发送给 LLM 使用。输出支持 XML/Markdown/JSON/纯文本四种格式，提供每文件与整仓的 token 计数、基于 Tree-sitter 的 --compress 代码压缩、遵循 .gitignore 等忽略规则、Secretlint 凭据检测，并可通过 --remote 打包远端仓库、--include-logs 附带 git 日志。安装方式为 npm 全局安装、npx 免安装运行或 Docker 镜像。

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

- 单条命令打包整个仓库，输出 XML/Markdown/JSON/纯文本格式
- token 计数与 Tree-sitter 代码压缩降低上下文占用
- 遵循 .gitignore/.ignore/.repomixignore，内置 Secretlint 凭据检测
- 支持远端仓库打包、stdin 文件列表与 git 日志附带

## 适用场景

- 把代码库发给 AI 助手做代码审查与重构建议
- 基于打包文件生成项目文档或测试用例
- 量化仓库 token 量以规划 LLM 上下文
- 以 JSON 输出结合 jq 做程序化处理

## 场景标签

 · 领域:开发者工具/LLM 工作流

## 证据(README 行号)

> L39: 📦 Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file.
> L64: - **AI-Optimized**: Formats your codebase in a way that's easy for AI to understand and process.
> L231: Once you have generated the packed file, you can use it with Generative AI tools like ChatGPT, DeepSeek, Perplexit

## 星数曲线

```mermaid
xychart-beta
    title "yamadashy/repomix 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 29369 --> 30173
    line [29436, 29455, 29477, 29489, 29509, 29542, 29569, 29592, 29618, 29631, 29667, 29720, 29774, 29819, 29838, 29862, 29889, 29917, 29942, 29988, 30006, 30014, 30038, 30058, 30073, 30087, 30106]
```

2026-11-26 29,436 → 2026-12-25 30,106（+670）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `01f205361598` · [字段定义](../../DATASET.md)*
