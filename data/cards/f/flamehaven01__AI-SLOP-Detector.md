# flamehaven01/AI-SLOP-Detector

⭐ 129 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/flamehaven01/AI-SLOP-Detector) · [官网](https://flamehaven.space/work/ai-slop-detector/) · 个人维护

**检测 AI 生成代码中空函数与虚假文档的静态分析器**

本地确定性静态分析器，扫描 Python、JS/TS、Go、Rust 代码中的结构性警示信号：返回常量的空壳函数、吞错处理、未被读取的参数、遗留 TODO/dbg 宏等 57 条规则，并按文件给出 0-100 分。面向开发者与 AI agent：提供终端/HTML/PDF 报告、CI 门禁、pre-commit 钩子、VS Code 扩展，以及绑定 SHA-256 的 AI 工作单、MCP 服务器和 snapshot/prove 修复核验回路。分析全程本地运行，无 API key、无模型下载、无网络调用；不判定代码由人还是 AI 写成。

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

- 57 条规则覆盖 Python (39)、JS/TS (8)、Go (6)、Rust (4)，每文件 0-100 分
- AI 工作单绑定被扫描文件的 SHA-256，禁止用抑制注释隐藏告警
- snapshot/prove 修复核验回路，输出 REVIEWABLE/HOLD 凭据
- 同一输入产生字节一致的 JSON，分析过程无网络调用

## 适用场景

- 在 CI 中设置门禁拦截含空壳函数的 AI 生成代码
- 给 AI agent 下发结构化工作单并核验其修复结果
- 作为 VS Code 扩展在编码时查看行内告警与文件得分
- 用 pre-commit 钩子在提交前做代码质量检查

## 场景标签

 · 领域:开发者工具/代码质量

## 证据(README 行号)

> L40: AI-SLOP Detector is a static analyzer for that gap. It reads your code without
> L49: - **Local only**: no API key, no model download, no network call during a scan
> L262: |**Claude Code skill**|`cp -r claude-skills/slop-detector ~/.claude/skills/`: a review loop of `review`, `pulse`, 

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `249a143e4348` · [字段定义](../../DATASET.md)*
