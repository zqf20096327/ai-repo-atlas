# sligter/LandPPT

⭐ 3,677 · Python · NOASSERTION · 推送 2026-12-29 · [GitHub](https://github.com/sligter/LandPPT) · [官网](https://landppt.com) · 个人维护 · 中文 README

**给用户把主题或文档自动生成为可编辑 PPT 的 LLM 平台**

基于大语言模型的演示文稿生成平台，输入主题或上传文档后经需求确认、大纲编辑、并行生成产出 HTML/SVG 幻灯片，支持演讲稿、逐页配音、讲解视频及 PDF/PPTX/HTML/图片/DOCX/Markdown 多格式导出。生成流程可按角色（大纲、幻灯片、讲稿等）分别指定模型；提供 Streamable HTTP MCP 服务与 OpenAI 兼容接口供智能体自动化调用；支持账号体系、GitHub/Linux Do OAuth 与多租户部署。本地运行需 Python 3.11+，生产部署经 Docker Compose 编排 PostgreSQL、Valkey、RustFS 与 Worker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双模式生成：HTML 标准模式与 SVG 模板包快速模式（支持从 pptx/potx/ppsx 创建模板包）
- 多模型按角色路由：大纲、幻灯片、编辑、模板、讲稿可分别指定模型
- 内置 MCP 服务与 OpenAI 兼容接口，支持智能体自动化调用
- 讲稿生成、Edge-TTS/Fish Audio 配音与 ffmpeg 导出 1080p MP4 讲解视频

## 适用场景

- 把 PDF、Word、Markdown 等文档自动转成可编辑幻灯片
- 为生成的 PPT 配演讲稿、逐页配音和讲解视频
- 通过 MCP 让智能体自动化批量生成演示文稿

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: 基于大语言模型的演示文稿生成平台：输入主题或上传文档，生成可编辑的 HTML / SVG 幻灯片，并支持演讲稿、逐页配音、讲解视频与多格式导出。
> L47: - **多模型与按角色路由**：支持 OpenAI、Anthropic Claude、Google Gemini、Azure OpenAI、Ollama 以及兼容 OpenAI 协议的接口（DeepSeek、Moonshot、Qw

## 星数曲线

```mermaid
xychart-beta
    title "sligter/LandPPT 星数(近 20 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-30"]
    y-axis "stars" 3649 --> 3680
    line [3653, 3651, 3654, 3655, 3659, 3660, 3664, 3667, 3668, 3667, 3670, 3671, 3673, 3672, 3673, 3674, 3675, 3677, 3678, 3677]
```

2026-12-01 3,653 → 2026-12-30 3,677（+24）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `5938d2e99cdb` · [字段定义](../../DATASET.md)*
