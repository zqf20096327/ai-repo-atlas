# RITIK-12/wspx

⭐ 3 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/RITIK-12/wspx) · [官网](https://ritik.io/blog/wspx/) · 个人维护

**让 AI agent 搜索、编辑并版本管理 vLLM 上模型权重的工具集**

wspx 以 CLI 与 Python 库形式提供一组权重空间编程工具：对开放权重模型做架构映射、权重检索、激活探测、定向编辑（消融、低秩写入、概念重映射等），并用测试套件、置信区间与 placebo 对照评估每次修改，支持 commit/revert/bisect 等版本控制操作。驱动 agent 可为 Claude/GPT/Gemini 的 API 或 CLI，也可通过 MCP 由本地 agent 驱动。运行于 Modal 账户或本机（Linux/macOS/Windows），导出格式含 patch、merged safetensors、PEFT adapter 与 GGUF。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对模型权重提供 grep、探测、激活 patch 等结构化检索与编辑工具
- 内置权重级版本控制：commit、diff、branch、bisect、blame、revert
- 测试套件支持 held-out/blind 划分与 placebo null band 对照评估
- 导出 patch、merged safetensors、PEFT adapter、GGUF 并可推送 Hugging Face Hub

## 适用场景

- 让 agent 定位并移除导致模型循环输出的权重方向
- 对模型做可控的概念重映射并跑回归与 canary 测试
- 将实验编辑导出为 patch 或 adapter 供下游使用

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: An agentic harness for weight space programming.
> L7: wspx gives an AI agent (or you) the tools to change a model's weights the way it
> L126: The agent that works in a session is its driver, set with `--driver` or in

## 星数曲线

```mermaid
xychart-beta
    title "RITIK-12/wspx 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-21"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-21 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `a1bce258f4fb` · [字段定义](../../DATASET.md)*
