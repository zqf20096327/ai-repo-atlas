# flamehaven01/AI-SLOP-Detector

⭐ 137 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空函数与虚假文档的本地静态分析器**

面向 Python、JS/TS、Go、Rust 的本地确定性静态分析工具，检测空实现、吞错、虚构文档等 AI 生成代码中的结构性警告信号（57 条规则），并为文件打 0-100 缺陷分。分析过程不联网、不需 API key、相同输入输出字节级一致。面向开发者与 AI agent：提供终端/HTML/PDF 报告、VS Code 扩展、CI 门禁（soft/hard 模式）、快照+prove 修复验证回路，以及给 agent 的 AI 工作单（绑定 SHA-256、禁止用抑制注释隐藏警告）与 MCP 服务器。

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

- 57 条规则覆盖 Python(39)/JS/TS(8)/Go(6)/Rust(4)，输出文件:行号:规则:修复建议
- 快照+prove 机制区分真修复、抑制注释与删除符号
- AI 工作单绑定文件 SHA-256，每条规则要求 agent ACK/REJECT 应答
- 同一分析后端提供终端、VS Code 扩展、CI 门禁与 MCP 服务器

## 适用场景

- 在 CI 中设门禁，合并前拦截缺陷分过高的代码
- 让 AI agent 按工作单修复后用 prove 验证是否真修好
- 评审 AI 助手生成的代码，找出空实现与吞错

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L8: Local, deterministic static analysis for Python, JavaScript/TypeScript, Go and Rust,
> L42: and gives every file a 0-100 score (higher = more warning signs). It does not
> L50: - **Everywhere you work**: terminal, VS Code, CI gates, pre-commit, AI agents (CLI JSON and a Claude Code skill)

## 星数曲线

```mermaid
xychart-beta
    title "flamehaven01/AI-SLOP-Detector 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-24"]
    y-axis "stars" 122 --> 138
    line [123, 124, 126, 127, 129, 130, 131, 132, 133, 134, 136, 135, 136, 137, 137]
```

2026-11-25 123 → 2026-12-24 137（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `cac0db9915c2` · [字段定义](../../DATASET.md)*
