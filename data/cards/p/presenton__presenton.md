# presenton/presenton

⭐ 12,327 · TypeScript · Apache-2.0 · 推送 2026-12-16 · [GitHub](https://github.com/presenton/presenton) · [官网](https://presenton.ai) · 组织维护

**开源 AI 演示文稿生成器与 API，自托管生成可编辑 PPTX**

Presenton 通过提示词或上传文档生成演示文稿，支持内置模板、自定义 HTML/Tailwind 模板、拖拽编辑界面，并导出可编辑的 PPTX/PDF。用户可自带 API key 接入多家模型提供商，或用 Ollama 本地运行模型。提供 AI 演示生成 API、MCP 服务器、多用户工作区与管理面板。运行方式包括 Docker 一键部署、Electron 桌面应用（macOS/Windows/Linux）及云部署；另有企业版特性（Helm/K8s、SSO、审计日志）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 演示生成 API 与内置 MCP 服务器，可经 Model Context Protocol 调用
- 支持 Ollama/LM Studio 本地模型及多家云提供商，BYOK 模式
- 可编辑 PPTX/PDF 导出，支持自定义模板与拖拽编辑
- 多用户工作区、内置管理面板与 Docker/GPU 支持

## 适用场景

- 从提示词或文档快速生成商业报告与路演 PPT
- 自托管 API 服务为团队批量生成演示文稿
- 通过 MCP 让 agent 流程中生成幻灯片
- 离线私有环境下用本地模型生成演示内容

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L15: # Open-Source AI Presentation Generator and API (Gamma, Canva, Beautiful AI, Decktopus, Presentations AI Alternativ
> L29: - Works with Ollama, LM Studio, OpenAI, Gemini, Vertex AI, Azure OpenAI, Amazon Bedrock, Fireworks, Together AI, An
> L44: Create presentations from a prompt, an uploaded document, or your own PowerPoint design. Choose from built-in templ

## 星数曲线

```mermaid
xychart-beta
    title "presenton/presenton 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 11894 --> 12351
    line [11932, 11950, 11964, 11976, 11980, 11985, 12004, 12037, 12050, 12062, 12073, 12078, 12084, 12102, 12122, 12137, 12150, 12167, 12184, 12202, 12240, 12249, 12261, 12277, 12293, 12313]
```

2026-11-17 11,932 → 2026-12-16 12,313（+381）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `06a7faed8e9f` · [字段定义](../../DATASET.md)*
