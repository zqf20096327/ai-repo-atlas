# flamehaven01/AI-SLOP-Detector

⭐ 131 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空壳与虚假文档的本地静态分析器**

面向开发者与 AI agent 的本地静态分析器，针对 Python、JS/TS、Go、Rust 检测空函数、虚假文档、被吞错误等结构性警示信号，为每个文件给出 0-100 分与 57 条规则命中。分析全程本地确定性运行，无需 API key、模型下载或网络调用，且不判断代码出自人还是 AI。为 agent 提供 AI 工单（绑定文件 SHA-256）、snapshot/prove 修复循环、MCP server 与 Claude Code skill；可通过 pip、npm、VS Code 扩展安装，并支持 CI 门禁与 pre-commit。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 条规则覆盖 Python(39)、JS/TS(8)、Go(6)、Rust(4)
- 本地确定性分析：无 API key、无模型下载、扫描期间无网络调用
- AI 工单绑定文件 SHA-256，配套 snapshot/prove 修复验证循环
- 提供 MCP server、Claude Code skill 与本地 REST API 接入 agent

## 适用场景

- 在 CI 门禁中拦截 AI 生成的高分警示代码合并
- 让 AI agent 按工单修复空壳函数并由 prove 验证结果
- 用 VS Code 扩展在编辑器内查看行级警示与文件评分

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8: Local, deterministic static analysis for Python, JavaScript/TypeScript, Go and Rust,
> L40: AI-SLOP Detector is a static analyzer for that gap. It reads your code without
> L49: - **Local only**: no API key, no model download, no network call during a scan

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 14 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10"]
    y-axis "stars" 109 --> 133
    line [111, 112, 114, 116, 117, 120, 121, 123, 124, 126, 127, 129, 130, 131]
```

2026-11-11 111 → 2026-12-10 131（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `478b5491fc15` · [字段定义](../../DATASET.md)*
