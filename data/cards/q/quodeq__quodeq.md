# quodeq/quodeq

⭐ 32 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/quodeq/quodeq) · [官网](https://quodeq.ai) · 组织维护

**本地运行的 AI 代码质量与安全扫描器，按可自定义标准评分**

Quodeq 是 MIT 许可的开源 CLI/仪表盘工具，用用户选择的 AI 模型按 ISO 25010 六个质量维度及自定义标准审查代码库。每条发现标明违反的规则、文件行号、原因与修复计划，输出 0-10 分评分、代码地图与历史对比；安全发现附 CWE 编号。无账号、无遥测、本地运行；可接入现有 AI CLI（Claude Code、Codex、Gemini CLI 等）、OpenRouter key 或经 Ollama/llama.cpp 使用本地模型。支持 PR/CI 集成、SARIF 上传与 .quodeqignore。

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

- 按 ISO 25010 六维度及自定义标准逐条评分（0-10）
- 发现含规则、文件行号、原因与修复计划，安全项附 CWE 编号
- 可复用现有 AI CLI 或本地模型（Ollama/llama.cpp），代码不出本机
- 支持 PR 审查、CI 流水线与 SARIF 上传到 code scanning

## 适用场景

- 扫描代码库获取质量与安全评分并确定优先修复项
- 把团队自己的风格指南/规范写成可评分的标准
- 在 CI 流水线中产出扫描结果并上传 SARIF

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  AI-powered code quality and security scanner
> L12: Quodeq reviews a codebase with the AI model you choose, against standards you can read and change: the six quality 
> L33: 2. **Have a model at hand.** quodeq works with an AI CLI you already use (Claude Code, Codex, Gemini CLI, Antigravi

## 星数曲线

```mermaid
xychart-beta
    title "quodeq/quodeq 星数(近 3 点)"
    x-axis ["2026-11-11", "2026-11-26", "2026-12-10"]
    y-axis "stars" 30 --> 33
    line [31, 32, 32]
```

2026-11-11 31 → 2026-12-10 32（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `014b526c822e` · [字段定义](../../DATASET.md)*
