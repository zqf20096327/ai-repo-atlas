# IvenKooLab/minimax-h3-turing

⭐ 32 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/IvenKooLab/minimax-h3-turing) · 个人维护 · 中文 README

**在 2080Ti 22G 上本地运行 MiniMax H3 视频生成的实测手册**

面向在 Turing (sm_75) 架构显卡（2080Ti 22G/11G）上本地运行 MiniMax H3 视频生成的用户的实测手册与工作流集。提供六个可直接导入的 ComfyUI 工作流（t2v/i2v）、零依赖 Python 库 h3-turing（层级预设、ComfyUI 客户端、A/B 测评工具）、13 条 FAQ 与各加速路线的结论表（W4A8 量化、T8 BlockCache、PDD LoRA 回移植）。全部结论来自真实生产管线，附复现环境与基准数据集文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个实测验证的 ComfyUI 工作流（t2v/i2v × 成片/草稿 + PDD 层级）
- 零依赖 Python 库 h3-turing：层级预设、ComfyUI 客户端、A/B 基准工具
- 13 条实测 FAQ 与各加速路线的可行/不可行结论表
- 同种子 A/B 对照测量方法与基准数据集文档

## 适用场景

- 在 2080Ti 等老 Turing 显卡上跑通 MiniMax H3 本地视频生成
- 为低显存环境选择可用的量化与加速路线
- 排查 ComfyUI 队列、量化加载、显存溢出等运行问题
- 复现并自行开展生成速度的 A/B 对比实验

## 场景标签

`视频生成` `模型量化` · 领域:内容生成

## 证据(README 行号)

> L7: **A field-tested handbook for running MiniMax H3 local video generation on a 2080Ti 22G mod card (Turing / sm_75).**
> L9: Every conclusion here comes from a real production pipeline, not paper math. Applies to all Turing (sm_75) GPUs — 20
> L19: - ✅ **Six ready-to-import workflows** (t2v/i2v, each with a final-shot tier and a T8 fast-draft tier, plus a PDD ul

## 星数曲线

```mermaid
xychart-beta
    title "IvenKooLab/minimax-h3-turing 星数(近 9 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-16", "2026-11-18", "2026-11-28", "2026-11-29", "2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 23 --> 33
    line [24, 25, 26, 27, 28, 29, 31, 32, 32]
```

2026-11-12 24 → 2026-12-11 32（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `bd0b91ca21b8` · [字段定义](../../DATASET.md)*
