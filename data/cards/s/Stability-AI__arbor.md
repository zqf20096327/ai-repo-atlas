# Stability-AI/arbor

⭐ 124 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/Stability-AI/arbor) · [官网](https://arbor.jdihlmann.com) · 组织维护

**用约束网格控制文本生成 3D 资产的模型与工具**

Arbor 基于 TRELLIS（text-to-3D XL）构建，保持其权重冻结，新增几何路由器与适配器读取用户放置的约束网格（hull 覆盖面、avoidance 避让体、touch 接触面），从文本提示加约束生成 3D 网格资产，输出 PLY/GLB。提供 CLI（arbor-generate）、Python 管线、Gradio demo 与 Blender 描述文件插件（远程经 SSH 隧道桥接）。推理需 Linux + NVIDIA GPU（峰值约 14 GB 显存），权重从 Hugging Face 首次使用时下载。代码与权重采用 Stability AI Community License。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三类约束（hull/avoidance/touch）几何条件控制生成，hull 部件可带文本标签
- 冻结 TRELLIS 主干 + 可训练适配器与 hull 解码适配器，约束体素化于 512³
- 提供 Blender 插件：在 Blender 内画约束、生成后回导场景
- 附带两个 benchmark 切分（32 手工 + 128 生成约束集）与复现脚本

## 适用场景

- 让生成的家具贴合已规划的包围体并避开障碍区域
- 在 Blender 里画简单约束块迭代产出可摆入场景的 3D 资产
- 按 benchmark 指标复现论文结果或训练自己的适配器

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L9: Arbor generates a 3D object from a text prompt **and** constraint meshes you place in 3D:
> L17: Hull parts can carry a text label ("seat", "handle") that tells the model what that part is. Arbor is built on TREL

## 星数曲线

```mermaid
xychart-beta
    title "Stability-AI/arbor 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-24", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 112 --> 125
    line [113, 115, 118, 119, 120, 121, 122, 123, 124, 124]
```

2026-12-02 113 → 2027-01-01 124（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ba564e4376c0` · [字段定义](../../DATASET.md)*
