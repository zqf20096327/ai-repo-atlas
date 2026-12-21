# waygeance/AutoATS

⭐ 59 · TypeScript · MIT · 推送 2026-01-27 · [GitHub](https://github.com/waygeance/AutoATS) · 个人维护

**为求职者按职位描述定制 ATS 友好简历的本地 AI 工具**

基于 Next.js/TypeScript/Tailwind 的 Web 应用：用户粘贴职位描述后，通过本地 Ollama（LLaMA 3）模型从项目池中选取最相关项目、改写摘要并针对 ATS 关键词优化内容，经 pdflatex 编译生成 PDF 简历下载。所有 AI 处理在本地完成，无 Docker 依赖。需自行在 LaTeX 模板中维护个人项目池，运行需 Node.js、pdflatex（TeX Live）与 Ollama 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取职位描述后自动选取相关项目并生成优化简历
- 本地 pdflatex 编译输出 PDF，无需 Docker
- 全部 AI 处理经本地 Ollama 运行，不调用云端
- 提供 /api/generate-resume 与 /api/status 接口

## 适用场景

- 针对具体职位描述定制简历内容
- 生成适配 ATS 筛选的简历 PDF
- 本地运行避免简历数据外发

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: AI-powered resume builder that optimizes your resume for specific job descriptions using local AI (Ollama). Built wi
> L7: - 🤖 **AI-Powered Optimization**: Uses Ollama (LLaMA 3) to analyze job descriptions and optimize your resume
> L10: - 📄 **PDF Generation**: Professional PDF output via local pdflatex (no Docker required)

## 星数曲线

```mermaid
xychart-beta
    title "waygeance/AutoATS 星数(近 4 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-14", "2026-12-21"]
    y-axis "stars" 57 --> 60
    line [59, 58, 59, 59]
```

2026-12-09 59 → 2026-12-21 59（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `c803b9a27bb6` · [字段定义](../../DATASET.md)*
