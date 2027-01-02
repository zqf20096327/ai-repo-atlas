# hunterhogan/hunterFormsBS

⭐ 15 · Python · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/hunterhogan/hunterFormsBS) · 个人维护

**面向音乐源分离的通用频段切分 PyTorch 库**

以单一 `BandSplitRotator` 类统一 BS 风格与 mel-band 两种频段布局，将两者视为同一核心设计的不同配置，支持非重叠、运行时自动构建 mel 频段与自定义 Boolean 滤波器组三种模式。基于 PyTorch 实现，含 STFT、注意力、掩码估计、损失计算等类型化构建块，支持 RoPE/PoPE 位置编码切换、可选 HyperACE 分割分支，以及可选的 SageAttention 加速（需手动安装）。面向需要源分离模型实现与迁移旧代码库的开发者与研究者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一入口类统一 BS-style、mel-style、自定义频段布局
- RoPE/PoPE 位置编码切换与可选 HyperACE 掩码估计分支
- flash_attn 与 SageAttention 可选注意力加速路径
- 完全类型化（py.typed），附带文献引用与迁移说明

## 适用场景

- 将人声/伴奏等音乐源分离模型切换到不同频段布局
- 加载旧 BS-style 检查点并排查 mask_estimator_depth 尺寸不匹配
- 研究自定义频段划分对源分离效果的影响

## 场景标签

 · 领域:音频/机器学习

## 证据(README 行号)

> L3: A flexible frequency-band splitter for music source separation, organized around a single separator family that can 
> L10: Instead of treating BS-style and mel-band layouts as separate Python entry points, this package treats them as diff
> L43: - `hunterFormsBS.bandSplitRotator.BandSplitRotator` is the primary unified entry point and the only public separato

## 星数曲线

```mermaid
xychart-beta
    title "hunterhogan/hunterFormsBS 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-30", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [14, 15, 15]
```

2026-12-04 14 → 2027-01-02 15（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `4fed0343f583` · [字段定义](../../DATASET.md)*
