# simonzhang-film/minimax-h3-comfyui-workflows

⭐ 4 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/simonzhang-film/minimax-h3-comfyui-workflows) · 个人维护 · 中文 README

**面向 ComfyUI 用户的 MiniMax H3 参考图生视频+音频工作流集**

提供两个零自定义节点的原生 ComfyUI 工作流 JSON，调用 MiniMax H3 Ref2VA 模型从最多 6 张参考图生成 24fps 视频与立体声/口型同步音频。12GB 版面向 RTX 3060 等消费级 GPU（INT8 量化 + 8 步 Turbo LoRA，720p），旗舰版面向 A100/Colab G4 高显存环境（BF16，1344×768，10.1 秒，8/24 步双模式切换）。附带权重下载脚本、Colab 一键笔记本、提示词指南及可装入编码 agent 的技能包。MIT 许可，模型权重遵循上游许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两个 100% 原生 ComfyUI 工作流，无需自定义节点
- 最多 6 个同步参考图槽位，输出 24fps 视频+原生立体声/口型同步对白
- 12GB 消费版与高显存旗舰版双工作流，含 8 步草稿/24 步成品双模式切换
- 提供跨平台权重下载脚本与 Colab 一键运行笔记本，及可安装到编码 agent 的技能包

## 适用场景

- 在 RTX 3060 12GB 本地 GPU 上做多参考图生视频
- 在 Colab/A100 上渲染 10 秒 1344×768 成片
- 用参考图控制角色形象并生成口型同步对白

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L12: Production-tested, **zero-custom-node** ComfyUI workflows for **MiniMax H3 Reference-to-Video & Audio (Ref2VA)** — 
> L16: 1. **12GB Consumer Edition (`RTX 3060 12GB`)** — Pruned INT8 UNET + INT8 Video VAE + 8-step Turbo LoRA for local `1
> L17: 2. **High-VRAM Flagship Edition (`A100 80GB / Colab G4 96GB`)** — Full BF16 (or unpruned INT8) UNET + FP16 Video VA

## 星数曲线

```mermaid
xychart-beta
    title "simonzhang-film/minimax-h3-comfyui-workflows 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-21 4 → 2026-12-22 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `d5d1d4b2b06b` · [字段定义](../../DATASET.md)*
