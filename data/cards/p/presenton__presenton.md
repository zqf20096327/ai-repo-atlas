# presenton/presenton

⭐ 12,376 · TypeScript · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/presenton/presenton) · [官网](https://presenton.ai) · 组织维护

**开源自托管 AI 演示文稿生成器与生成 API，Gamma 的替代品**

Presenton 提供 Web、桌面与 API 三种形态的 AI 演示文稿生成服务：从提示词或上传文档生成可编辑的 PPTX/PDF 幻灯片，内置商业与教育类模板，支持 HTML+Tailwind CSS 自定义模板、拖拽编辑与导出。模型接入采用 BYOK 机制，支持 OpenAI、Gemini、Anthropic、Ollama 等多种供应商及任意 OpenAI 兼容端点，文本与图像生成可分别配置；内置 MCP Server 可通过 Model Context Protocol 调用生成能力。部署方式包括 Docker（含 GPU 镜像与 docker-compose）、Electron 桌面应用、Railway/DigitalOcean 一键部署；企业版提供 Kubernetes Helm chart、审计日志与 SSO/OIDC/SCIM 认证。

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

- 从提示词或文档生成完全可编辑的 PPTX/PDF 演示文稿
- BYOK 多供应商接入（OpenAI/Gemini/Anthropic/Ollama/任意 OpenAI 兼容端点）
- 内置 MCP Server 与 AI 演示文稿生成 API，可作团队 API 服务部署
- Docker 一键部署（含 GPU 镜像）与 Electron 桌面应用（Mac/Windows/Linux）

## 适用场景

- 自托管生成商业报告、路演与教学幻灯片并导出 PPTX
- 把演示文稿生成能力作为 API 接入自己的产品流程
- 本地运行开源模型，保证生成内容不出本机
- 通过 MCP 在其他 agent 应用中调用幻灯片生成

## 场景标签

 · 领域:办公/内容生成

## 证据(README 行号)

> L15: # Open-Source AI Presentation Generator and API (Gamma, Canva, Beautiful AI, Decktopus, Presentations AI Alternativ
> L29: - Works with Ollama, LM Studio, OpenAI, Gemini, Vertex AI, Azure OpenAI, Amazon Bedrock, Fireworks, Together AI, An
> L30: - Comes with AI Presentation Generation API

## 星数曲线

```mermaid
xychart-beta
    title "presenton/presenton 星数(近 26 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 11938 --> 12401
    line [11976, 11980, 11985, 12004, 12037, 12050, 12062, 12073, 12078, 12084, 12102, 12122, 12137, 12150, 12167, 12184, 12202, 12240, 12249, 12261, 12277, 12293, 12313, 12327, 12352, 12363]
```

2026-11-20 11,976 → 2026-12-19 12,363（+387）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `4e48723bbfc8` · [字段定义](../../DATASET.md)*
