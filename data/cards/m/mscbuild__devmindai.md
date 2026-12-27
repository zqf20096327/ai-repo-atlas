# mscbuild/devmindai

⭐ 3 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/mscbuild/devmindai) · [官网](https://github.com/mscbuild/devmindai) · 个人维护

**开发者的 AI 代码分析工作台：理解代码、生成文档与测试建议**

开源 AI 开发者工具包，由 Next.js 前端仪表盘与 FastAPI 后端组成：导入 GitHub 仓库或上传 ZIP 后，扫描源码并调用所选 AI 模型，产出代码质量/缺陷/性能/安全分析、Markdown 文档、pytest 测试建议、架构审查与错误解释报告。提供 REST API 与暗色主题仪表盘。支持 Ollama 本地运行或任意 OpenAI 兼容 API；AI 分析前必须配置 AI 提供商。当前版本不自动执行生成的代码与测试。MIT 许可，提供 Docker 与手动两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接 GitHub 仓库或上传 ZIP 后由 AI 生成代码分析、文档、测试建议与架构审查
- 支持 Ollama 本地模型与 OpenAI 兼容 API 两种提供商，可自定义端点
- 通过 FastAPI 暴露 REST API（项目管理、分析、报告、设置）
- Docker Compose 一键启动前端(3000)与后端(8000)

## 适用场景

- 接手陌生仓库时让 AI 生成结构解读与改进建议
- 为 Python 项目生成文档与 pytest 测试示例
- 粘贴报错信息，结合项目上下文获得调试建议

## 场景标签

`代码审查` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L7: DevMind AI is an open-source AI-powered developer toolkit designed to help developers understand, analyze, document,
> L9: Connect a GitHub repository, upload your source code, select an AI model, and let DevMind AI help you understand you
> L11: Run AI locally with Ollama or connect to an OpenAI-compatible API. Your development workflow, your models, your con

## 星数曲线

```mermaid
xychart-beta
    title "mscbuild/devmindai 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d0bd0bee325b` · [字段定义](../../DATASET.md)*
