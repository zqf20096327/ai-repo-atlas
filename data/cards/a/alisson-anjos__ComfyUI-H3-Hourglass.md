# alisson-anjos/ComfyUI-H3-Hourglass

⭐ 71 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/alisson-anjos/ComfyUI-H3-Hourglass) · 个人维护

**ComfyUI 节点：无需训练加速 MiniMax-H3 视频采样约 1.85 倍**

为 ComfyUI 提供的单节点插件，使 MiniMax-H3 的中间 transformer 块在更少、更大的合并 token 上运行，首尾块保留原生 token，并通过 22 KB 线性探针检测人脸区域使其保持完整分辨率。在 RTX 5090、2048x1152 测试中采样时间缩短约 1.7-1.85 倍，无需训练或额外模型。限制包括细节偏软、约 30 px 小人脸/快速运动/小字质量下降、不支持去噪掩码，宽高须为 64 的倍数。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 中间块 2x2 token 合并，视频 token 减少 2.5-4 倍
- 内置人脸探针保护小脸区域的原生 token 分辨率
- 无需训练、无额外模型，git clone 即装
- 提供示例工作流与 pytest 测试（CPU 上的小型随机 H3 模型）

## 适用场景

- 在 ComfyUI 中以 2048x1152 更快生成 MiniMax-H3 视频
- 在可接受画质折衷的前提下缩短视频采样时间
- 通过 last_blocks/face_percent 参数在速度与人脸质量间调节

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Faster MiniMax-H3 video at "2K", with no training and no extra model.**
> L23: ## Install
> L103: **MiniMax H3 Token Hourglass**: `MODEL` in, `MODEL` out. Every input also has a tooltip in ComfyUI.

## 星数曲线

```mermaid
xychart-beta
    title "alisson-anjos/ComfyUI-H3-Hourglass 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-30"]
    y-axis "stars" 3 --> 77
    line [9, 71]
```

2026-12-28 9 → 2026-12-30 71（+62）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `734bc693fd18` · [字段定义](../../DATASET.md)*
