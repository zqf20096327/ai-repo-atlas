# adybag14-cyber/Abliteration

⭐ 29 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/adybag14-cyber/Abliteration) · [官网](https://adybag14-cyber.github.io/Abliteration/) · 个人维护

**面向安全研究者的大模型消融（去拒答）方法手册**

一份关于 LLM abliteration（权重层面移除拒答方向）的活页手册，收录从 Arditi 2024 到 2025–2026 的方法、环境配置、前沿技术与可运行脚本，覆盖 DIM/ORBA/COSMIC 等方法与 94 条原始文献目录。提供 C++26 CLI 工具（estimate/bake/hook/eval）、Rust GUI 工作流与可选 Python 脚本，面向授权安全测试、固件 QA 与基准评测人员。README 多处以研究记录口吻标注未验证结论与风险。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 收录 2024–2026 主流 abliteration 方法与 94 条原始文献目录
- 提供 C++26 CLI（estimate/apply/hook/eval）与可选 Python 脚本
- 面向初学者的本地模型改进流程（Heretic 路线 + 回滚步骤）
- 标注各方法的验证状态、风险与可复现性限制

## 适用场景

- 在授权渗透测试/固件分析中避免模型误拒合法诊断命令
- 按教程对本地 Ollama/LM Studio 模型执行去拒答操作并回滚
- 查阅 abliteration 研究文献地图与各方法的证据记录

## 场景标签

`网络安全` `科研工具` `教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: **Goal:** the most complete abliteration guide on the internet — every major **method**, **setup**, **bleeding-edge 
> L7: Living handbook for **LLM abliteration** (weight-level refusal-direction surgery) plus **agentic security** stacks f
> L73: ## What is abliteration?

## 星数曲线

```mermaid
xychart-beta
    title "adybag14-cyber/Abliteration 星数(近 12 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-14", "2026-12-15", "2026-12-20", "2026-12-21"]
    y-axis "stars" 17 --> 30
    line [18, 20, 21, 22, 23, 24, 25, 26, 27, 28, 29, 29]
```

2026-11-22 18 → 2026-12-21 29（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `1c792357d736` · [字段定义](../../DATASET.md)*
