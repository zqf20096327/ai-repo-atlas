# ashfordeOU/grasp

⭐ 34 · TypeScript · NOASSERTION · 推送 2026-11-02 · [GitHub](https://github.com/ashfordeOU/grasp) · [官网](https://ashfordeou.github.io/grasp) · 个人维护

**给开发者的代码架构可视化与 150 工具 MCP 服务器**

Grasp 将 GitHub/GitLab 仓库或本地代码目录转换为交互式架构图，基于 tree-sitter AST 分析生成依赖图、安全扫描、DORA 指标、ORM 追踪与 git 变更影响等。以多种形态分发：两个 HTML 文件组成的浏览器应用（零安装、代码不出本机）、npm 全局安装的 CLI 与 MCP 服务器（供 Claude Code/Cursor 等 agent 调用）、VS Code/JetBrains 插件及 Chrome/Firefox 浏览器扩展。内置多 LLM 聊天层（默认关闭，API key 仅存 localStorage），支持本地 Ollama 自动探测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 150 个 MCP 工具 + 8 Resources + 2 Prompts，支持 35 种语言分析
- 浏览器端零安装运行，代码不离开本机、无账号无 cookie
- 多模态知识图谱：摄取 PDF/DOCX/图片 OCR/音视频（本地 Whisper）并入图查询
- 供应链安全：OSV.dev 依赖 CVE 扫描、SBOM/SARIF 生成、SLSA L2 npm 溯源

## 适用场景

- 接手新团队代码库时快速生成架构地图与热点定位
- 让 Claude Code/Cursor 等 AI agent 通过 MCP 工具读取仓库上下文
- 安全审查：扫描依赖 CVE、生成 SBOM/SARIF 报告
- 工程管理者跨仓库查看 DORA 指标与技术债务

## 场景标签

`知识图谱` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L48: **Grasp** turns any GitHub or GitLab repository — cloud or self-hosted — or local codebase into an interactive arch
> L62: |**11 AI providers** *(+ unlimited via routers)*|Direct: Anthropic Claude (3 models), OpenAI (GPT-4o + o-series), G
> L88: |MCP-native — works with Claude Code, Cursor, Copilot, Continue, etc.|✅ 150 tools, 8 Resources, 2 Prompts|

## 星数曲线

```mermaid
xychart-beta
    title "ashfordeOU/grasp 星数(近 5 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-27", "2026-12-08"]
    y-axis "stars" 30 --> 35
    line [31, 32, 33, 34, 34]
```

2026-11-08 31 → 2026-12-08 34（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 low · 依据 README sha `cef28ec0ac49` · [字段定义](../../DATASET.md)*
