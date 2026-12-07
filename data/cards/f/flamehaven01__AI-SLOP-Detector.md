# flamehaven01/AI-SLOP-Detector

⭐ 129 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空壳函数与虚假注释的静态分析器**

面向 Python、JS/TS、Go、Rust 的本地确定性静态分析工具，检测空函数、吞错误、未被使用的参数、虚假文档等 AI 生成代码中的结构性警告信号，并为每个文件给出 0-100 分。57 条规则以 Python AST 为主；不判断代码由人还是 AI 写成，只报告代码内容。分析全程本地运行，无需 API key、模型下载或网络调用。为 AI agent 提供工作单（绑定文件 SHA-256）、MCP 服务器、Claude Code 技能与 snapshot/prove 修复回路；另提供 VS Code 扩展、CI 门禁与 pre-commit 钩子。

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

- 57 条规则覆盖 Python(39)/JS/TS(8)/Go(6)/Rust(4)，输出 0-100 文件评分
- AI 工作单将每项绑定到被扫描文件的 SHA-256，文件变更即作废
- snapshot/prove 修复回路输出 REVIEWABLE/HOLD 回执，由人最终裁决
- 本地确定性运行：无 API key、无模型下载、扫描期间无网络调用

## 适用场景

- 在 CI 中设置门禁，拦截含空壳实现的 AI 生成代码合入
- 让 AI agent 按工作单修复代码后用 prove 验证
- 在 VS Code 中边写代码边查看发现的警告信号
- 审查 AI 助手提交的补丁是否只是让警告消失

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8: Local, deterministic static analysis for Python, JavaScript/TypeScript, Go and Rust,
> L49: - **Local only**: no API key, no model download, no network call during a scan
> L264: |**MCP server**|`slop-detector mcp --root .` on the official MCP SDK (`[mcp]` extra, Python 3.10+): the AI report,

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 100 --> 131
    line [102, 111, 112, 114, 116, 117, 120, 121, 123, 124, 126, 127, 129, 129]
```

2026-11-07 102 → 2026-12-07 129（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `24115d9c342f` · [字段定义](../../DATASET.md)*
