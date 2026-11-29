# flamehaven01/AI-SLOP-Detector

⭐ 124 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空函数与虚假文档的静态分析器**

针对 Python、JavaScript/TypeScript、Go、Rust 的静态分析器，读取代码而不运行，报告空实现、被吞错误、未使用参数、占位宏等 57 条规则的发现项，并给每个文件打 0-100 缺陷分。无需 API key、无网络调用、输出确定性 JSON。面向编写或审查 AI 生成代码的开发者，提供 CLI、VS Code 扩展、CI 门禁模式、pre-commit 钩子，以及面向 AI agent 的 JSON 输出、工作单、MCP 服务器与 Claude Code 技能。修复由 agent 完成，工具只做前后测量，由人审批。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 57 条规则覆盖 Python(39)/JS/TS(8)/Go(6)/Rust(4)，本地静态分析无需网络与 API key
- 同一输入输出字节级一致的 JSON，每文件 0-100 缺陷分
- AI 工作单绑定文件 SHA-256，禁止抑制式修复，snapshot/prove 闭环验证
- 提供 VS Code 扩展、CI 硬门禁、MCP 服务器与 Claude Code 技能

## 适用场景

- 在 CI 中拦截包含空函数与虚假文档的 AI 生成提交
- 让 AI agent 按工作单修复代码后用 prove 验证
- 本地审查 AI 助手产出的代码质量信号
- 为四语言项目生成 HTML/PDF/Markdown 审查报告

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L38: AI-SLOP Detector is a static analyzer for that gap. It reads your code without
> L41: tell whether a person or an AI wrote the code; it reports what is in the code.
> L45: - **Local only**: no API key, no model download, no network call during a scan

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 15 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-29"]
    y-axis "stars" 100 --> 126
    line [104, 105, 106, 107, 102, 111, 112, 114, 116, 117, 120, 121, 123, 124, 124]
```

2026-10-27 104 → 2026-11-29 124（+20）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5e2bd06c4e4f` · [字段定义](../../DATASET.md)*
