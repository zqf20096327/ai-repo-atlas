# tjamescouch/hair-trigger

⭐ 3 · HTML · MIT · 推送 2026-12-31 · [GitHub](https://github.com/tjamescouch/hair-trigger) · [官网](https://tjamescouch.github.io/hair-trigger/) · 个人维护

**浏览器岛屿火炮游戏：由小型视觉语言模型在 WebGPU 上客户端运行对战**

Hair Trigger 是一款双岛弹道导弹与资源策略游戏，包含 3D 风场、浅水洋流模拟与考虑横风的 argmin 导弹瞄准；物理部分以 Selection Calculus（.sel）编写并编译到 WebGPU WGSL、WebGL2 与 JavaScript。核心玩法由小型视觉语言模型 100% 客户端驱动，默认经 hf2sel 加载 Apache-2.0 的 SmolVLM-256M-Instruct，流式读取 safetensors 到融合 WebGPU 推理管线，可切换其他 Hugging Face 模型。另支持人类亲身游玩与 Meta Quest WebXR 手部追踪 VR，提供 gymnasium 像素环境 WebSocket 桥与训练管线。安装通过 npm 构建。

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

- hf2sel 零 PyTorch 浏览器 VLM 推理：流式加载 safetensors 到 WebGPU（SigLIP 视觉塔 + RoPE/GQA/SwiGLU 解码器）
- 以 .sel 编写的物理模拟：3D 风场弹道、ABM 拦截碎片平流、512² 浅水洋流、NURBS 地形
- Meta Quest WebXR 手部追踪的 FPV 无人机与第一人称游玩
- 气泡直接显示原始模型 token，无预制回退与手工 logit 掩码

## 适用场景

- 在浏览器里观看小型 VLM 客户端自动对战的导弹策略游戏
- 让不同 Hugging Face VLM 模型在 Settings 中切换互相对战
- 用 gymnasium 像素环境做纯像素强化学习实验
- 在 Meta Quest VR 中用手势亲自指挥作战

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L7: Hair Trigger is a two-island ballistic missile and resource strategy game commanded by small vision-language models 
> L15: - **Zero-PyTorch Browser VLM (`hf2sel`):** Defaults to Apache-2.0 `HuggingFaceTB/SmolVLM-256M-Instruct`, streaming 

## 星数曲线

```mermaid
xychart-beta
    title "tjamescouch/hair-trigger 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `7661cc608a21` · [字段定义](../../DATASET.md)*
