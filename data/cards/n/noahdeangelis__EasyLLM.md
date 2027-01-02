# noahdeangelis/EasyLLM

⭐ 7 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/noahdeangelis/EasyLLM) · 个人维护

**用 3 个 YAML 文件从零预训练 LLM 的框架**

基于 PyTorch 与 Hugging Face 构建的轻量预训练框架：通过 3 个 YAML 文件配置模型架构、训练参数、数据集混合与自定义 BPE 分词器，训练管线处理数据流式加载、分词、切片、检查点与模型保存。支持从检查点恢复训练、BF16 混合精度、内存映射加载 token 分片，训练中可生成样例输出监控进度。安装方式为克隆仓库并 pip 安装依赖。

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

- 3 个 YAML 文件配置架构、训练参数与数据集混合
- 基于所选数据集自动构建 BPE 分词器
- Hugging Face 数据集流式加载与 token 分片（NumPy 二进制）
- 检查点保存与中断恢复（含优化器/调度器/RNG 状态）

## 适用场景

- 从零预训练自己的小规模语言模型
- 用不同数据集按权重混合训练
- 中断后从检查点恢复训练

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: EasyLLM is a lightweight, yaml configured language model pretraining framework built with PyTorch and Hugging Face.
> L7: Configure your model architecture, training parameters, tokenizer and dataset mixture through just 3 YAML files. The

## 星数曲线

```mermaid
xychart-beta
    title "noahdeangelis/EasyLLM 星数(近 4 点)"
    x-axis ["2026-12-14", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4 --> 8
    line [5, 6, 7, 7]
```

2026-12-14 5 → 2027-01-02 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `97dc65c4f690` · [字段定义](../../DATASET.md)*
