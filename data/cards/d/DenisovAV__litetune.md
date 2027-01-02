# DenisovAV/litetune

⭐ 13 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/DenisovAV/litetune) · [官网](https://litetune.dev) · 个人维护

**小模型端侧微调 CLI：转换并核验可在设备上运行的模型文件**

命令行工具，流程为五步：prepare 校验数据并做可复现的训练/留出切分、tune 做 LoRA 或全量微调、convert 转为 LiteRT-LM 的 .litertlm 或 ONNX Runtime GenAI 目录、verify 在 CPU/GPU/NPU 上对比转换前后模型、bundle 打包产物。输入 JSONL 数据或 LeRobot 机器人策略数据集，输出可加载到手机、笔记本、开发板、机器人的模型文件。明确不用于从零训练大模型或服务器端服务，仅支持 LiteRT/LiteRT-LM/ONNX 运行时（不支持 GGUF、Core ML）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prepare/tune/convert/verify/bundle 五阶段流水线，各阶段独立缓存环境
- verify 在留出数据上量化报告转换带来的精度损失区间
- 支持语言模型（Gemma 3/4、Qwen、LFM2、FunctionGemma 等）与机器人策略（SmolVLA、GR00T N1.7）
- Windows convert litertlm 不可用时提供 convert onnx 替代路径

## 适用场景

- 把微调后的小模型转成手机/笔记本可运行的端侧文件
- 训练客服意图分类器并核验转换后精度
- 为机器人策略生成 LiteRT/ONNX 产物并在离线环境核验

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L5: **litetune is an open-source command-line tool that fine-tunes a small model on your data,
> L16: |**Out**|a `.litertlm` for LiteRT-LM (a whole model, or a LoRA file on a shared base) or a folder for ONNX Runtime 
> L31: "does the converted file still answer like the original?". **It is not for** training a large
> L32: model from scratch, serving a model on a server, or runtimes other than LiteRT, LiteRT-LM and

## 星数曲线

```mermaid
xychart-beta
    title "DenisovAV/litetune 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-26", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-18 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `c0d6f84f724c` · [字段定义](../../DATASET.md)*
