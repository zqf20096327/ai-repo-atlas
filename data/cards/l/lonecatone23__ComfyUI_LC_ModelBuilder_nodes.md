# lonecatone23/ComfyUI_LC_ModelBuilder_nodes

⭐ 23 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/lonecatone23/ComfyUI_LC_ModelBuilder_nodes) · 个人维护

**ComfyUI 模型合并节点包：供用户做 checkpoint/LoRA 合并编辑与量化**

lonecatone23 开发的 ComfyUI 自定义节点包，与其 LC123/LC_AV 节点包分离以保持依赖轻量。提供 Krea2/Anima/MOSS/H3 等模型的分块合并（可拖拽 per-block 比例曲线与命名预设）、LoRA 编辑/合并/块扫描/提取、模型量化（fp8、int8、nvfp4、GGUF Q8_0 至 Q2_K）、VAE 合并与保存、模型指纹识别库及元数据清理等约 30 个节点。部分 LoRA 节点标注为 BETA 测试阶段，作者提示保存前用固定种子测试并保留原始文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Krea2 等 4 类模型的分块合并节点，带可拖拽曲线与命名预设
- 模型量化支持 fp8/mxfp8/nvfp4/int8/int4 与 GGUF Q8_0–Q2_K
- 指纹库与识别节点可还原模型的合并配方与 LoRA 强度
- LoRA 编辑/合并/块扫描节点标注为 BETA

## 适用场景

- 在 ComfyUI 内按块比例合并两个 checkpoint
- 把多个 LoRA 烘焙进模型并按块控制强度
- 量化已有模型生成更小的文件副本
- 扫描 LoRA 各块对角色脸或全图的影响

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # ComfyUI LC Modelbuilder Nodes
> L3: Model and checkpoint merging tools by lonecatone23. Companion pack to ComfyUI_LC123_nodes and ComfyUI_LC_AV_nodes, k
> L44: 💡 The merge itself isn't custom tensor math. It builds the same prefix-to-ratio mapping ComfyUI's own `ModelMergeKr

## 星数曲线

```mermaid
xychart-beta
    title "lonecatone23/ComfyUI_LC_ModelBuilder_nodes 星数(近 3 点)"
    x-axis ["2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-12-26 22 → 2027-01-01 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f456bdebf220` · [字段定义](../../DATASET.md)*
