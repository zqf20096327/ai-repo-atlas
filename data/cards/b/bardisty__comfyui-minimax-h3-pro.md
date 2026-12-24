# bardisty/comfyui-minimax-h3-pro

⭐ 4 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/bardisty/comfyui-minimax-h3-pro) · [官网](https://registry.comfy.org/nodes/minimax-h3-pro) · 个人维护

**为 ComfyUI 加速 MiniMax H3 视频生成并提供角色参考、口型同步等节点的插件包**

基于 ComfyUI 原生 MiniMax H3 支持构建的社区节点包（非 MiniMax 官方）。提供 Fast Sampling 加速节点（宣称约 2-5 倍采样速度）、2K 高清二次处理、帧 0 锁定原图、Claude/本地 LLM 自动写提示词、角色参考生成、音频驱动口型同步，以及 Viggle Remake 分块渲染长镜头。通过 ComfyUI-Manager 或 git clone 安装，依赖较新版本 ComfyUI，基础 H3 模型约 42 GB。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Fast Sampling 节点接入模型线路，宣称约 2-5 倍采样加速并降低峰值 VRAM
- Image to Video 节点锁定帧 0 为源图而非重绘
- 支持 Claude API 或本地视觉 LLM（如 Qwen3-VL 8B）自动生成结构化提示词
- Viggle Remake 分块采样支持长镜头角色替换与场景编辑

## 适用场景

- 在 ComfyUI 中从照片或文本生成视频并做 2K 高清二次精修
- 让老照片开口说话（音频驱动口型同步）
- 长镜头中替换角色或修改场景环境
- 用 Claude 自动编写 H3 结构化提示词

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L10: A community ComfyUI node pack built on top of ComfyUI's native MiniMax H3 support (not affiliated with MiniMax). Th
> L18: **Fast Sampling** (`MODEL -> MODEL`) speeds up H3 sampling by roughly 2-5x over ComfyUI's stock nodes and cuts peak

## 星数曲线

```mermaid
xychart-beta
    title "bardisty/comfyui-minimax-h3-pro 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-22", "2026-12-24"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-24 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e7d91d6f819a` · [字段定义](../../DATASET.md)*
