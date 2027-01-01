# imDarshanGK/AI-dev-assistant

⭐ 99 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/imDarshanGK/AI-dev-assistant) · [官网](https://qyverixai.onrender.com/app) · 个人维护

**面向开发者的代码分析工作台：解释、调试、改进建议与项目级扫描**

基于 FastAPI 的代码分析工作台：粘贴代码或上传 ZIP 项目，返回语言检测、英文解释、基于规则与 Python AST 的 bug 检测（带行号与修复建议）、0-100 质量评分与前后 diff。核心分析不依赖 LLM API key 即可运行；配置后 /chat 与建议可升级为 LLM 输出。另支持 WebSocket 实时协作、CycloneDX SBOM 导出、OSV 依赖漏洞审计、GitHub Action PR 机器人与 VS Code 扩展。数据库默认 SQLite，可配置 PostgreSQL。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则式 + Python AST 深度分析，无需 LLM API key 即可运行
- 支持 OpenAI、Groq、Ollama 或任意 OpenAI 兼容 provider 接入，含降级回退
- 项目 ZIP 分析（最多 20 文件）生成评分、依赖清单与 CycloneDX 1.5 SBOM
- WebSocket 多人实时协作与 GitHub Action PR 评论机器人

## 适用场景

- 提交代码前检测 bug 与质量评分
- 上传项目 ZIP 生成依赖 SBOM 与漏洞审计
- 团队共享会话中协作审查代码
- 在 PR 中自动分析变更文件并评论结果

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5:  An open-source AI-powered developer assistant that detects bugs, explains code in plain English, gives actionable i
> L42: |**Ask AI**|Chat about your specific code - answered by an LLM when configured, or a rule-based fallback when not|
> L77: |**LLM-Ready**|Plug in OpenAI, Groq, Ollama, or any OpenAI-compatible provider via env vars - with retry/backoff an

## 星数曲线

```mermaid
xychart-beta
    title "imDarshanGK/AI-dev-assistant 星数(近 13 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 79 --> 100
    line [81, 80, 83, 84, 86, 87, 89, 90, 93, 94, 96, 98, 99]
```

2026-12-03 81 → 2027-01-01 99（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `072fba5dcbdf` · [字段定义](../../DATASET.md)*
