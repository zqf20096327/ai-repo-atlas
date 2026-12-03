# ulyssestenn/omt

⭐ 51 · Python · MIT · 推送 2026-11-17 · [GitHub](https://github.com/ulyssestenn/omt) · 个人维护

**本地 Ollama 模型跑分对比 CLI：同一提示词测试多个模型**

仅依赖 Python 标准库的单文件 CLI：把同一提示词（可附图片或 UTF-8 文本/代码文件）在本地 Ollama 模型上运行多次，逐次落盘并生成 summary.md 对比表（输出 token 数、tokens/s、耗时、加载时间、上下文占用）。支持交互式问答与全量命令行旗标两种用法，可控制 temperature、thinking 档位、system prompt、Ollama 生成选项；输入超限时主动判失败而非让 Ollama 静默截断。限制：依赖本地已运行的 Ollama 且模型已拉取；非 UTF-8 文件（PDF/Word）不接受；脚本内函数非稳定接口。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一提示词对多个本地模型批量运行并并排对比
- 仅用 Python 标准库，无需 pip install
- 输入超出上下文窗口时停止运行并记录失败，避免静默截断
- 支持 thinking 档位控制、vision 模型自动筛选与 OLLAMA_HOST 远程主机

## 适用场景

- 为我的任务挑选最合适的本地 Ollama 模型
- 对比同一模型多次运行的输出稳定性
- 把模型测试写成脚本做无人值守批量跑

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: A small, dependency-free CLI for running the same prompt — optionally with
> L6: can compare models (or compare repeated runs of one model) side by side.
> L8: It uses only the Python standard library: no `pip install` required.

## 星数曲线

```mermaid
xychart-beta
    title "ulyssestenn/omt 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-06", "2026-11-08", "2026-11-14", "2026-12-02", "2026-12-03"]
    y-axis "stars" 48 --> 52
    line [49, 50, 49, 50, 51, 51]
```

2026-10-31 49 → 2026-12-03 51（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `93bb075858a0` · [字段定义](../../DATASET.md)*
