# 1cyberlangke1/moss-image-mini-encoder

⭐ 17 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/1cyberlangke1/moss-image-mini-encoder) · 个人维护 · 中文 README

**为 MOSS-Image 提供小参数量 Qwen3.5 文本编码器替换方案**

该项目将 MOSS-Image 默认的 9B 文本编码器替换为 0.8B/2B/4B 的 Qwen3.5，通过 6 层特征抽头与 Ridge 闭式解训练线性投影适配器，将隐藏状态映射到 4096 维输入 DiT，提供 bf16/int8/w4a8 多档量化。README 给出各档显存估算与基准对比数据，并说明小模型在专名识别、画面文字渲染上与 9B 存在差距。以 ComfyUI 自定义节点（MossCLIPLoader）形式接入工作流，代码与适配器权重按 Apache 2.0 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 0.8B/2B/4B 三档学生模型配合 6 层特征抽头的线性投影适配器
- bf16/int8/w4a8 量化版本，最小档显存估算约 1.02 GB
- 提供 MossCLIPLoader ComfyUI 节点，接口兼容官方 CLIPLoader
- 包含 10 条提示词 × 多档位的基准评测文档

## 适用场景

- 消费级显卡上运行 MOSS-Image 时降低文本编码器显存占用
- 在 ComfyUI 工作流中加载小尺寸 Qwen3.5 编码器
- 按显存预算在 0.8B/2B/4B 档位间选择合适的量化版本

## 场景标签

`图像生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L5: MOSS-Image 官方默认的 9B 文本编码器体积较大，在消费级显卡上运行时显存压力明显。本项目使用较小尺寸的 **Qwen3.5 (0.8B / 2B / 4B)** 替换原生 9B 文本编码器，通过线性投影或 LoRA 微调
> L87: 把整个仓库放进 `ComfyUI/custom_nodes/` 下，重启 ComfyUI 即可：

## 星数曲线

```mermaid
xychart-beta
    title "1cyberlangke1/moss-image-mini-encoder 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-06", "2026-12-15", "2026-12-28"]
    y-axis "stars" 13 --> 18
    line [14, 15, 16, 17, 17]
```

2026-11-29 14 → 2026-12-28 17（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `d7c5a2fd6717` · [字段定义](../../DATASET.md)*
