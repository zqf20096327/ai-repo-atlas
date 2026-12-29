# fideus-labs/KonfAI

⭐ 19 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/fideus-labs/KonfAI) · [官网](https://fideus-labs.github.io/KonfAI/) · 组织维护

**医疗影像 AI 的 YAML 声明式训练/推理引擎**

以 YAML 文件声明完整医学影像方法并运行的引擎：TRAIN/PREDICTION/EVALUATION/TRANSFORM 四个工作流覆盖分割、合成与配准，支持任意大小影像的分块外存处理与显存预算控制。配套发布模型一键运行（21 个 Apps）、3D Slicer 扩展、浏览器端助手 Studio、面向 MCP 客户端的工具包 Scout/MCP，以及统一基准 FidOpt。Apache-2.0，Python 3.11+，pip 安装，支持 CPU 运行示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每工作流一个 YAML，实验全部以文本文件声明并版本化，运行后回写完整配置
- 分块外存读写与重叠融合，内存为预算而非影像大小限制
- 兼容 PyTorch/MONAI 模型导入（konfai.import_bundle）与 Python 函数式调用
- 21 个发布 Apps 统一 infer/eval/uncertainty/fine-tune 四条命令，权重来自 Hugging Face

## 适用场景

- 用一条命令对 CT/MRI 运行发布的分割或配准模型
- 把分散在脚本中的实验配置改为可版本化复现的 YAML
- 接入 Claude Code 等 MCP 客户端让 agent 编辑并验证训练配置
- 在 3D Slicer 中对场景体数据运行分割与配准

## 场景标签

`模型评测` `推理引擎` `微调` · 领域:评测与运维

## 证据(README 行号)

> L26: **KonfAI describes a medical-imaging method in YAML files and runs it.** One file per workflow trains a model,
> L176: |**KonfAI MCP**|The whole loop as tools for Claude Code, Codex or any MCP client|`pip install konfai-mcp`|

## 星数曲线

```mermaid
xychart-beta
    title "fideus-labs/KonfAI 星数(近 3 点)"
    x-axis ["2026-11-30", "2026-12-27", "2026-12-29"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-30 18 → 2026-12-29 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `a4e01806ac94` · [字段定义](../../DATASET.md)*
