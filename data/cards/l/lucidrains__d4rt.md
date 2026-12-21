# lucidrains/d4rt

⭐ 77 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/lucidrains/d4rt) · 个人维护

**DeepMind D4RT 动态场景重建论文的 PyTorch 实现**

对 DeepMind 论文《Efficiently Reconstructing Dynamic Scenes One D4RT at a Time》的第三方 PyTorch 实现，以 pip 包发布。支持多视角视频输入，当 video_max_views > 1 且开启 cross_video_attn 时自动启用 WorldRoPE 交叉视频注意力。README 以用法示例为主，包含单视角与多视角两段代码，不含预训练权重加载说明；引文区列出主论文及 WorldRoPE 等相关文献。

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

- D4RT 论文 PyTorch 实现并发布至 PyPI
- 支持多视角视频的跨视频注意力（cross_video_attn）
- video_max_views > 1 时自动启用 WorldRoPE
- 附主论文与 6 篇相关工作的 BibTeX 引文

## 适用场景

- 按论文方法对动态场景做 4D 重建
- 在多视角视频上实验跨视频注意力机制
- 作为研究代码参考复现 D4RT 论文结果

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L5: Implementation of D4RT, Efficiently Reconstructing Dynamic Scenes, by Chuhan Zhang et al. from Deepmind
> L10: $ pip install d4rt
> L22: For multi-view videos with cross-video attention, WorldRoPE is enabled automatically when `video_max_views > 1` and

## 星数曲线

```mermaid
xychart-beta
    title "lucidrains/d4rt 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 76 --> 78
    line [77, 77]
```

2026-11-22 77 → 2026-12-21 77（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `61fc678f652a` · [字段定义](../../DATASET.md)*
