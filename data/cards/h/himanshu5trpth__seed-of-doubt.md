# himanshu5trpth/seed-of-doubt

⭐ 9 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/himanshu5trpth/seed-of-doubt) · 个人维护

**为 ML/科学实验提供种子协议审计与多 seed 复现检验的 CLI 技能**

以 CLI（seedcheck）与多平台 agent 技能形式分发的实验审计工具：用 Python AST 静态扫描训练脚本中的随机种子与数据划分泄漏（DET-01~DET-08），将预注册的 seed 协议以 SHA-256 哈希封存，在隔离目录内运行带超时与上限的多 seed 试验，记录崩溃/NaN/超时等每种结局，检测 seed=42 单点胜出而多 seed 均值翻转的情形，并输出终端/JSON/Markdown/LaTeX/离线 HTML 报告。面向 ML 研究者、学生与 CI 维护者。核心运行时需 Python 3.10+，零第三方依赖；torch/numpy/scikit-learn 为可选，仅用于记录环境快照。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 基于 ast.parse 的只读静态扫描，覆盖 8 类确定性隐患（未设种子、cudnn.benchmark、PYTHONHASHSEED 等）
- 预注册协议经 SHA-256 封存，篡改锁定字段触发 PROTOCOL_AMENDED
- 隔离目录内受限多 seed 运行，显式记录 OK/FAILED_NONZERO/TIMEOUT/NAN_METRIC 等状态
- 检测 Seed-42 rank flip 并输出 LaTeX tabular 与离线 HTML Seed Ledger

## 适用场景

- 报告 benchmark 结果前审计训练脚本的种子与划分泄漏
- 在 CI 流水线中用 --fail-on-flip 阻断单 seed 排名翻转
- 为学生与实验室统一管理多 seed 对照实验并导出论文用表格

## 场景标签

`模型评测` `科研工具` · 领域:评测与运维

## 证据(README 行号)

> L9: Seed of Doubt (`seedcheck` / `/seedcheck`) acts as a skeptical lab reviewer for Python machine learning and scientif
> L38: The core runtime requires Python 3.10 or newer and zero third-party packages. When `torch`, `numpy`, or `scikit-lea
> L36: |GitHub / CLI|`seed-of-doubt/SKILL.md` with runtime, launchers, and tests|Run `seedcheck --help` locally or load th

## 星数曲线

```mermaid
xychart-beta
    title "himanshu5trpth/seed-of-doubt 星数(近 6 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 10
    line [3, 4, 5, 8, 9, 9]
```

2026-12-10 3 → 2026-12-26 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `6e2c9a417f94` · [字段定义](../../DATASET.md)*
