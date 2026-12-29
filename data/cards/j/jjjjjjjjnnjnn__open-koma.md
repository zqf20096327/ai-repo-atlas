# jjjjjjjjnnjnn/open-koma

⭐ 5 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jjjjjjjjnnjnn/open-koma) · [官网](https://huggingface.co/spaces/JiajunRong/open-koma-demo) · 个人维护 · 中文 README

**8 GB 显卡本地运行的动漫视频生成导演流水线**

Apache-2.0 的本地文生视频导演编排工具：输入一句自然语言愿望，经 5 阶段流水线（StoryRoom 剧本、ShotDirector 分镜、Voice-First 配音、前缀续接与 Real-CUGAN 4K 上采样、G1-G6 评审器与 19 条修复路由）输出带分镜结构与配乐的视频。默认纯 CPU 离线模板运行（零外部守护进程、零顶层 torch），扩散渲染经可选 ComfyUI external_legacy 模式执行；代码基准为 RTX 5060 Laptop 8 GB。安装为 git clone + pip install -e，另有 koma-wish CLI 别名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 阶段管线：StoryRoom 剧本→ShotDirector 分镜→配音→上采样→评审修复
- G1-G6 纯 NumPy 评审器与 19 条确定性缺陷修复路由
- 4 种 prompt 方言（minimax_h3/wan22_apache/seedance_style/kling_style）
- 离线 CPU 模式零 GPU、零权重、零外部守护进程

## 适用场景

- 在 8 GB 显存的本机 GPU 上生成短动画片段
- 用一句愿望自动产出带分镜与配乐的短片
- 限制只用 Apache-2.0 权重做本地视频生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3:  Wish-to-Video, locally. Break closed-model paywalls.
> L47: 1. **StoryRoom 5-step script + `G6` (`koma_h3/wish_brain/story_room.py`, `critic/story_critic.py`)**
> L105: |`--execution-mode`|`native`|`native` (zero-daemon planner) or opt-in `external_legacy` (ComfyUI / external LLM)|

## 星数曲线

```mermaid
xychart-beta
    title "jjjjjjjjnnjnn/open-koma 星数(近 5 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 5, 5]
```

2026-12-23 3 → 2026-12-29 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `a3a0561ea6c3` · [字段定义](../../DATASET.md)*
