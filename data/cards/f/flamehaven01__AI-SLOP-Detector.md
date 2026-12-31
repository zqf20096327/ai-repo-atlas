# flamehaven01/AI-SLOP-Detector

⭐ 139 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测表面完成实则有缺陷代码的本地静态分析工具**

本地运行的静态分析 CLI：按 57 条规则扫描 Python/JS/TS/Go/Rust 代码，识别空函数、吞异常、未使用参数、todo!() 等“看似完成”的缺陷，输出 0-100 缺陷分。三步流程：查找问题、生成绑定文件 SHA-256 的 AI 工作单（含 VERIFY 问题与禁用修补约束）、用 snapshot/prove 对比修复前后判定警告是被修复还是被隐藏。不调用 API、不下载模型、扫描不联网，输出确定性可复现。提供 VS Code 扩展、MCP server 与 Claude Code 技能，不判定代码作者是否为 AI，且不自动批准任何修改。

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

- 57 条规则覆盖 Python(39)/JS-TS(8)/Go(6)/Rust(4)，每文件 0-100 缺陷分
- AI 工作单绑定文件 SHA-256，禁止用抑制注释等手段隐藏警告
- snapshot/prove 对比修复前后，区分 FIXED_CANDIDATE 与 suppressed
- 纯本地确定性运行：无 API key、无模型下载、扫描期无网络调用

## 适用场景

- CI 门禁中拦截含空实现或吞异常的代码合入
- 给编码 agent 下发带约束条件的修复工作单并核验结果
- 审查 AI 生成代码中表面完成但实际为空壳的函数

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L9: Finds code that looks finished but is not, hands it to you or your coding agent,
> L54: The tool never edits your code and never approves a change. **A person decides.**
> L61: - **Local only**: no API key, no model download, no network call during a scan

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 16 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-25", "2026-12-30", "2026-12-31"]
    y-axis "stars" 123 --> 140
    line [124, 126, 127, 129, 130, 131, 132, 133, 134, 136, 135, 136, 137, 138, 139, 139]
```

2026-12-02 124 → 2026-12-31 139（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `90c091b35c42` · [字段定义](../../DATASET.md)*
