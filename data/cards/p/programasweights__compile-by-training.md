# programasweights/compile-by-training

⭐ 18 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/programasweights/compile-by-training) · [官网](https://programasweights.com/playground?compiler=paw-ft-bs48) · 组织维护

**把自然语言函数描述编译为本地可复用 PAW 神经程序的训练式编译器**

用户提供函数的自然语言描述，工具调用教师模型生成输入输出示例，微调一个小型 PAW 解释器，产出 .paw 函数文件；编译完成后函数在本地运行，无需再次调用教师模型。实现集中在 compile.py，命令行可调整教师模型、示例数量、micro-batch-size、gradient-checkpointing 等参数。教师合成结果与 Mapper 资源会缓存以复用。需要 Python 3.10+、uv 与 OpenAI API key；默认配置面向约 40 GB 显存的加速器。设置 PAW_API_KEY 可获得更高的托管编译额度（可选）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 教师模型生成示例→微调本地 0.6B 解释器→打包为 .paw 函数的四步流程
- 编译产物在本地运行，不再依赖教师模型调用
- 主要编译选项（教师模型、批次参数等）均可用命令行参数调整
- 提供 --print-config/--help 与学术论文引用（EMNLP/NeurIPS preprint）

## 适用场景

- 把一个分类或模糊函数的规格编译成可离线调用的本地函数
- 科研中复现或扩展该训练式编译流程
- 在受限设备上用较小 batch/梯度检查点参数进行编译

## 场景标签

`科研工具` `微调` · 领域:学习与行业

## 证据(README 行号)

> L5: Compile by Training uses teacher models to generate examples, finetunes a small PAW interpreter, and produces a `.pa
> L53: 1. Compile the specification once with the fast PAW compiler to initialize the neural program.
> L62: If you use this compiler in research, please cite Compile by Training for the training-based compiler and Program-a

## 星数曲线

```mermaid
xychart-beta
    title "programasweights/compile-by-training 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-23 18 → 2026-12-22 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `e3546012de87` · [字段定义](../../DATASET.md)*
