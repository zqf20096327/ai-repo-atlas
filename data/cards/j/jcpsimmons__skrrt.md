# jcpsimmons/skrrt

⭐ 5 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/jcpsimmons/skrrt) · [官网](https://skrrt.pdl.wtf) · 个人维护

**定位并操控将语言模型推向特定人格的单个 MLP 神经元**

将论文《Persona Neurons》的单神经元转向方法打包为一条命令的 CLI 工具：按神经元写入向量与人格方向的余弦排序，用随机对照筛选，在留出提示上确认，并以 Jev 判分器打分，最终输出 report.md。支持 transformers 与 llama.cpp (GGUF) 两种后端及无 GPU 的 mock 模型；提供 skrrt mix 带推子的对话界面、全屏 TUI、预设保存与自动流程（从描述到预设）。流水线为固定规则，无人工或 LLM agent 参与决策。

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

- 四阶段 hunt 流水线：Rank/Screen/Confirm/Report，规则固定并写入报告
- 双后端：transformers 与 llama.cpp GGUF，另有无 GPU 的 mock 模型
- skrrt mix：每条人格一个命名推子的记忆对话，支持模型自操控（--self）
- skrrt auto 从一段描述自动生成人格文件、示例回复、hunt 与预设

## 适用场景

- 研究模型中控制人格表现的具体神经元
- 手动调节推子找到人格出现的剂量阈值
- 把已确认的神经元转向导出为 llama.cpp control vector

## 场景标签

 · 领域:LLM 可解释性/模型研究工具

## 证据(README 行号)

> L19: any model: rank neurons by the cosine between their write vector and a persona direction, screen
> L210: Four stages. Each writes its output into the run dir. No person and no LLM agent makes a decision in
> L234: `--out DIR`, `--backend auto|hf|llamacpp|mock`, `--backend-arg key=value`, `--judge auto|jev|self`.

## 星数曲线

```mermaid
xychart-beta
    title "jcpsimmons/skrrt 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-17 5 → 2026-12-19 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `e3c698a6f26d` · [字段定义](../../DATASET.md)*
