# xianyu-sheng/SmartBench

⭐ 53 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/xianyu-sheng/SmartBench) · [官网](https://xianyu-sheng.github.io/SmartBench/) · 个人维护 · 中文 README

**给安全/质量审计者用证据约束的 LLM 代码诊断工作台**

Python 编写的证据约束式代码诊断工作台：确定性分析器持有源码事实，LLM 仅能提出假设，经 resolver/validator 决定假设能否绑定到真实操作、类型与控制流，无法绑定的结论保持 unknown/abstained。覆盖资源泄漏、并发生命周期、错误处理、安全数据流等缺陷类别，支持 Python/Go 深度语义分析与多语言部分支持，输出 JSON/SARIF 报告。README 声明处于公测阶段，未建立通用未知 bug 的精确率/召回率，工作流为只读，需人工复核。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 事实/假设双通道架构：EvidencePack 区分 fact-* 与 hypothesis-*，证据门拒绝假设 ID 当事实
- 确定性 unified 分析无需 LLM，支持 JSON 与 SARIF 输出及 CI 退出码门控
- 25 例 50 快照 before/after 回归语料与 6 个真实上游发现（含 go-imap 已合并修复）
- check-branches 子命令跨活跃分支比对，检测发现是否已被修复

## 适用场景

- 对仓库做受控的、人工复核的 bug 审计
- 在向开源项目提交发现前检查活跃分支是否已修复
- 评估证据约束架构对 LLM 幻觉的抑制效果
- 复现已知并发与资源生命周期缺陷语料

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L15: **Evidence-constrained code diagnosis.** Deterministic analyzers own the source facts; an LLM may only *propose* hy
> L58: The intended user today is someone evaluating the architecture or performing a controlled, human-reviewed repositor
> L71: |Evidence-gated LLM review|defects outside the built-ins (panic paths, branch-specific leaks, concurrency call site

## 星数曲线

```mermaid
xychart-beta
    title "xianyu-sheng/SmartBench 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-21"]
    y-axis "stars" 25 --> 55
    line [27, 53, 53]
```

2026-12-14 27 → 2026-12-21 53（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `283a51a46cd0` · [字段定义](../../DATASET.md)*
