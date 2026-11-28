# flamehaven01/AI-SLOP-Detector

⭐ 124 · Python · MIT · 推送 2026-11-26 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**静态分析器：检测 AI 生成代码中的空函数、假文档与膨胀注释**

面向 Python、JavaScript/TypeScript、Go、Rust 的静态分析工具，在不运行代码的前提下报告疑似未完成的代码（如返回常量的存根函数、吞错处理器、未读取的参数、遗留的 todo!()），共 57 条规则，每个文件给出 0-100 缺陷分。全程本地运行，无 API key、无网络调用、输出确定性可复现。分发形态包括 PyPI 包、npm 包装器、VS Code 扩展、pre-commit 钩子与 CI 门禁（soft/hard/quarantine 三种模式），并为 AI agent 提供 CLI JSON、AI 工单（绑定文件 SHA-256）与 Claude Code 技能。注意 MCP server 实现与官方 stdio 规范不兼容，官方建议使用 CLI。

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

- 57 条规则覆盖四种语言，Python 用 AST，其他语言基础安装用 regex/token 读取器
- 确定性输出：同一输入产生字节级一致的 JSON，无需模型与网络
- AI 工单模式：每条目绑定被扫描文件的 SHA-256，禁止抑制注释等掩盖式修复
- VS Code 扩展、GitHub Actions CI 门禁、pre-commit 钩子、Claude Code 技能多形态接入

## 适用场景

- 在 CI 中设置门禁，拦截缺陷分过高或含关键模式的代码合入
- 让 AI agent 按工单修复代码后再扫描验证是否真正修复
- 审查 AI 助手生成的代码，找出通过常规 lint 的存根与假实现

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L38: AI-SLOP Detector is a static analyzer for that gap. It reads your code without
> L44: - **Deterministic**: the same input gives byte-identical JSON
> L45: - **Local only**: no API key, no model download, no network call during a scan

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 16 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-10-28", "2026-10-30", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-18", "2026-11-20", "2026-11-23", "2026-11-26", "2026-11-28"]
    y-axis "stars" 100 --> 126
    line [102, 104, 105, 106, 107, 102, 111, 112, 114, 116, 117, 120, 121, 123, 124, 124]
```

2026-10-26 102 → 2026-11-28 124（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `19c9a41b70c7` · [字段定义](../../DATASET.md)*
