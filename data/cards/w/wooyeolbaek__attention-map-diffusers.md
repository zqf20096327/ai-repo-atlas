# wooyeolbaek/attention-map-diffusers

⭐ 413 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/wooyeolbaek/attention-map-diffusers) · [官网](https://huggingface.co/spaces/We-Want-GPU/diffusers-cross-attention-map-SDXL-t2i) · 个人维护

**为 Hugging Face Diffusers 扩散模型生成注意力图可视化的工具**

面向 Hugging Face Diffusers 图像与视频管线的注意力捕获与可视化工具：在去噪过程中截取各关系（text→text、text→image、image→text、image→image 及视频对应关系）的交叉/自注意力图，输出叠加可视化、per-frame PNG 与可选 raw .pt 张量及 metadata。支持 FLUX、SD3/SDXL、Qwen-Image、Wan、CogVideoX、HunyuanVideo 等 17 个模型检查点。以 Python 库形式通过 pip 安装，附带 demo 脚本与 pytest 校验入口，默认保留末时间步与 head 均值，内置 8 GiB 累计捕获上限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 捕获 text↔image、text↔text、image↔image 四类关系及视频 text/video 关系的注意力图
- 覆盖 17 个图像/视频扩散模型检查点（FLUX、SD3.5、Qwen-Image、Wan、CogVideoX 等）
- 支持 raw .pt 张量保存、全时间步/逐层捕获与 8 GiB 内存防护
- 提供 pytest 校验、dry-run 与覆盖率审计脚本

## 适用场景

- 分析文生图/文生视频模型中 prompt 各 token 与图像区域的注意力对应
- 对比不同图像/视频扩散模型检查点的注意力行为
- 调参时排查注意力模块是否被正确捕获（layer/processor 报告）

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: Relation-aware attention capture and visualization for Hugging Face Diffusers
> L78: pip install attention-map-diffusers==1.1.0
> L100: from attention_map_diffusers import AttentionCapture, text_tokenizers

## 星数曲线

```mermaid
xychart-beta
    title "wooyeolbaek/attention-map-diffusers 星数(近 6 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-11-21", "2026-11-26", "2026-12-03", "2026-12-17"]
    y-axis "stars" 411 --> 416
    line [415, 414, 413, 412, 413, 413]
```

2026-11-18 415 → 2026-12-17 413（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0896d7fc35df` · [字段定义](../../DATASET.md)*
