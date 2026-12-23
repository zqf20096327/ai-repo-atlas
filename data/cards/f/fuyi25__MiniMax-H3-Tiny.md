# fuyi25/MiniMax-H3-Tiny

⭐ 200 · Python · Apache-2.0 · 推送 2026-11-24 · [GitHub](https://github.com/fuyi25/MiniMax-H3-Tiny) · [官网](https://fuyi25.github.io/MiniMax-H3-Tiny/) · 个人维护

**MiniMax H3 的结构化剪枝版本：更小显存做音视频生成**

对 MiniMax H3 Ref2VA 模型做结构化剪枝的发布：通过 AdaLN 低秩近似、按 block 影响移除 8/50 个 block、FFN 通道收窄三步将 33.1B 压至 17B/14B，产出多个检查点（含无训练剪枝版、few-step 蒸馏版、OKD 恢复版），支持文本+参考图联合生成视频与音频。附带剪枝与推理代码、diffusers pipeline、ComfyUI 单文件检查点与 INT8 版本；恢复（OKD）与 few-step 训练代码尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-24g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 17B 检查点由无训练剪枝直接得到
- 提供 6 步 few-step 检查点（可低至 4 步采样）
- 每个检查点附带 ComfyUI 单文件版与 INT8 版（INT8 显存约为 bf16 一半）
- 剪枝流程只需 24 条校准与 8 条调优片段

## 适用场景

- 在自己环境里用更小参数量的 H3 检查点生成带同步音频的视频
- 在 ComfyUI 中以单文件方式加载 H3-Tiny 检查点
- 复现或自行对官方 33B 模型执行剪枝流程

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L15: Joint video + audio generation from text and reference images, at about half the size of the original, with recover
> L101: The pipeline is the official diffusers MiniMax H3 workflow with the H3-Tiny transformer and step schedule
> L131: kernels. At 1344×768 and 243 frames on one H200, the DiT takes about 17 GB of VRAM instead of 33 GB, sampling runs

## 星数曲线

```mermaid
xychart-beta
    title "fuyi25/MiniMax-H3-Tiny 星数(近 22 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 19 --> 227
    line [36, 39, 51, 71, 88, 103, 115, 136, 153, 172, 184, 195, 196, 197, 205, 207, 210, 204, 205, 198, 200, 200]
```

2026-11-24 36 → 2026-12-23 200（+164）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `f54be3d422ba` · [字段定义](../../DATASET.md)*
