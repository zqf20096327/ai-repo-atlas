# LukmanDelgado/promptfoo

⭐ 581 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/LukmanDelgado/promptfoo) · [官网](https://lukmandelgado.github.io/promptfoo/) · 个人维护

**面向开发者的 LLM 评测与红队测试 CLI 参考页**

Promptfoo 的 Windows 参考页面，以从业者问答形式记录其用法：通过 YAML 配置组织测试用例与断言（contains、llm-rubric、similar、javascript 等），运行 promptfoo eval 评分输出并查看失败案例，支持多模型并排对比视图，可在上线前运行 promptfoo redteam 做漏洞扫描；配置文件可入库实现回归套件复用。页面自述为独立整理而非官方文档，MIT 许可，面向 AI 安全工程师与开发团队。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置的测试套件与多种断言类型评分
- 多模型并排对比视图与结果导出
- promptfoo redteam 漏洞扫描命令
- CLI 一条命令复用回归套件

## 适用场景

- 提示词或模型变更前运行回归测试
- 在多个模型供应商之间做并排对比选型
- 上线前对提示词做红队漏洞扫描

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L1: Promptfoo - LLM Evaluation and Red-Teaming CLI for Windows 10/11
> L26: Honestly, `promptfoo eval` is the first thing I run each morning. Our suite lives in a YAML config with about 220 t
> L60: Promptfoo is an open source project maintained by its own team, and this page is an independent write-up, not an of

## 星数曲线

```mermaid
xychart-beta
    title "LukmanDelgado/promptfoo 星数(近 9 点)"
    x-axis ["2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 0 --> 634
    line [45, 178, 267, 377, 435, 496, 574, 581, 581]
```

2026-12-24 45 → 2027-01-02 581（+536）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `22dd48e8f20e` · [字段定义](../../DATASET.md)*
