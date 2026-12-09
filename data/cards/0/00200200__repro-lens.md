# 00200200/repro-lens

⭐ 45 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/00200200/repro-lens) · [官网](https://00200200.github.io/repro-lens/) · 个人维护

**为 ML 开发者与编码 agent 检查实验可复现性的工具**

以 Python CLI 形式提供 ML 管线可复现性工具：静态扫描代码中已知的可复现性风险（不执行代码，仅用标准库）；verify 命令运行实验两次并对比声明的指标容差与 SHA-256 工件哈希；compare 对比重构前后的报告。内置 pre-commit 钩子、LSP 诊断，以及引导编码 agent 处理前后证据的 skill。README 明确声明扫描结果不证明科学有效性，verify 不隔离凭证与网络。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 静态检查无需 ML 依赖与 API key，不执行代码
- verify 运行两次实验，对比指标容差与工件 SHA-256 哈希
- 提供 pre-commit 钩子与标准 LSP 诊断
- 捆绑 agent skill 输出机器可读的判定与风险评估

## 适用场景

- 提交前扫描训练脚本中的可复现性风险（如未设 random_state）
- 重构训练代码后验证声明的输出未变化
- 让编码 agent 依据前后证据提出并检查修改

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L15: Catch reproducibility risks before a commit, replay an experiment, and compare outputs before and after a change. B
> L22: Repro Lens screens Python code for known reproducibility risks without executing it. Runtime verification compares 
> L26: * **Agent workflow:** A bundled skill guides an assistant through findings, proposed changes, and before/after evid

## 星数曲线

```mermaid
xychart-beta
    title "00200200/repro-lens 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-27", "2026-12-09"]
    y-axis "stars" 43 --> 46
    line [44, 45, 45]
```

2026-11-10 44 → 2026-12-09 45（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a97a9744b938` · [字段定义](../../DATASET.md)*
