# ludwig-ai/ludwig

⭐ 11,793 · Python · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/ludwig-ai/ludwig) · [官网](http://ludwig.ai) · 组织维护

**声明式低代码深度学习框架：YAML 配置训练微调 LLM 与多模态模型**

Ludwig 是一个声明式深度学习框架，用户通过 YAML 配置文件训练、微调和部署模型，覆盖 LLM 微调（SFT、DPO/KTO/ORPO/GRPO、LoRA 系 PEFT、QLoRA 量化、VLM 多模态微调）、表格/多模态分类、时序预测与图像分割等任务。提供 CLI 命令（train/predict/serve/generate_config）、REST API 服务、Ray 分布式训练后端、Optuna/Ray Tune 超参搜索，以及 Hugging Face Hub 上传与 vLLM 部署路径。需要 Python 3.12+ 与 PyTorch 2.7+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- YAML 配置驱动训练，无模板代码（ludwig train/predict/serve CLI）
- LLM 微调全谱系：SFT、DPO/KTO/ORPO/GRPO、LoRA/DoRA/VeRA/PiSSA、4-bit QLoRA
- 多模态输入支持文本/图像/音频/时序等 12 类特征，含 VLM 微调（LLaVA、Qwen2-VL、InternVL）
- 分布式训练（DDP/FSDP/DeepSpeed/Ray）与 vLLM、Ray Serve、KServe 部署路径

## 适用场景

- 用一行 YAML + LoRA 微调 Llama 类模型做指令跟随
- 对表格数据做分类/回归预测并自动搜索超参
- 训练图文多模态分类或语义分割模型
- 把训练好的模型导出并通过 REST API 或 vLLM 提供服务

## 场景标签

`微调` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L18: Ludwig is a **declarative deep learning framework** that lets you train, fine-tune, and deploy AI models — from LLM
> L31: **Tech stack:** Python 3.12 · PyTorch 2.7+ · Pydantic 2 · Transformers 5 · Ray 2.54

## 星数曲线

```mermaid
xychart-beta
    title "ludwig-ai/ludwig 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 11791 --> 11798
    line [11792, 11793, 11796, 11797, 11796, 11793, 11794, 11793, 11794, 11795, 11796, 11795, 11792, 11794, 11793]
```

2026-11-25 11,792 → 2026-12-24 11,793（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `3c2f019c2912` · [字段定义](../../DATASET.md)*
