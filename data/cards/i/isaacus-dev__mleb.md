# isaacus-dev/mleb

⭐ 41 · Python · MIT · 推送 2026-11-29 · [GitHub](https://github.com/isaacus-dev/mleb) · [官网](https://isaacus.com/mleb) · 组织维护

**法律文本嵌入模型基准 MLEB 的评测代码与结果集**

Isaacus 发布的 MLEB（Massive Legal Embedding Benchmark）评测代码仓库：包含 13 个覆盖多种文档类型、司法辖区、法律领域与任务的数据集构成的基准，scripts 目录提供基于 mteb 格式的嵌入模型评测脚本，results 目录存放已评测模型的完整结果，并可通过 export 脚本打包为 JSONL 供 MLEB 网站动态展示。用户通过修改 MODEL_IDS 列表指定待评模型，新增模型需添加 MLEBEvaluationModelConfig 配置。评测通过各嵌入模型提供商的 API key 调用完成。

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

- 13 个数据集构成的法律嵌入基准，覆盖多辖区、法律领域与任务
- scripts/mleb.py 一条命令运行嵌入模型评测，结果以 mteb 格式输出
- 通过 MODEL_CONFIGS 配置列表可添加新评测模型
- export.py 将全部结果打包为 JSONL 并用于官网展示

## 适用场景

- 评测某个嵌入模型在法律文本任务上的表现
- 将新嵌入模型接入 MLEB 评测流程并贡献结果
- 查看各嵌入模型的法律领域基准成绩数据

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L4: This repository contains the code used to evaluate embedding models on MLEB (available in the `scripts` directory), 
> L36: To evaluate embedding models on MLEB, you can simply run the `scripts/mleb.py` script, like so:
> L46: Results are written in the `mteb` format to the `results` directory.

## 星数曲线

```mermaid
xychart-beta
    title "isaacus-dev/mleb 星数(近 4 点)"
    x-axis ["2026-10-29", "2026-11-08", "2026-11-16", "2026-12-01"]
    y-axis "stars" 38 --> 42
    line [39, 40, 41, 41]
```

2026-10-29 39 → 2026-12-01 41（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `9e49ef3e0062` · [字段定义](../../DATASET.md)*
