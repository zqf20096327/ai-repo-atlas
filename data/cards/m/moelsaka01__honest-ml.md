# moelsaka01/honest-ml

⭐ 3 · Python · MIT · 推送 2026-11-14 · [GitHub](https://github.com/moelsaka01/honest-ml) · 个人维护

**给 AI 编码 agent 安装的 ML 诚实性技能包：拦截泄漏与夸大结果**

一组安装到 Claude Code、Codex、Cursor 等 agent 的技能（skills）包，包含六个技能：泄漏检测、诚实评估（基线/置信区间/单次测试集）、数据集审计、可复现运行、LLM 评测与代码审查打分。技能由指令触发，配套可选 Python 脚本加速检查；常驻上下文约 620 tokens，每个技能仅触发时加载全文。需要 Python 3.9+ 及 pandas、scikit-learn、numpy。README 自述对比实验仅基于单数据集三次配对，非基准测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 六个技能覆盖泄漏检测、基线与置信区间评估、数据集审计、可复现运行、LLM 评测、代码审查
- 每技能附带可选 Python 脚本（leakage_check.py、bootstrap_ci.py 等）
- 常驻上下文约 620 tokens，技能全文按需加载
- 演示数据集含四个植入泄漏，检测器可全部找出

## 适用场景

- 让编码 agent 训练模型前自动检查训练/测试泄漏
- 为 agent 生成的 ML 代码补充基线、误差区间与多种子评估
- 为提示词、RAG 和 agent 搭建可失败的评测集
- 对 ML 代码做优先级排序的审查并给出信任分

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L44: These are the same mistakes that sink Kaggle notebooks, papers, and production models. **honest-ml** teaches your a
> L50: |🔍 **leakage-hunter**|Hunts train/test contamination, target, temporal, group, and preprocessing leakage before any
> L54: |🤖 **llm-eval**|Real eval sets for prompts, RAG, and agents: programmatic graders, checked LLM-as-judge, flip repor

## 星数曲线

```mermaid
xychart-beta
    title "moelsaka01/honest-ml 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-19 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `fd0051e05f05` · [字段定义](../../DATASET.md)*
