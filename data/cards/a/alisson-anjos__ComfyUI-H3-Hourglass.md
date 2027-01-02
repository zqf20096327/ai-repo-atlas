# alisson-anjos/ComfyUI-H3-Hourglass

⭐ 96 · Python · GPL-3.0 · 推送 2026-12-28 · [GitHub](https://github.com/alisson-anjos/ComfyUI-H3-Hourglass) · 个人维护

**ComfyUI 插件：免训练加速 MiniMax-H3 视频采样**

两个 ComfyUI 自定义节点：Token Hourglass 将 MiniMax-H3 的中间 transformer 块改为处理合并后的更大 token，首尾块保留原生 token，并通过内置线性探针检测人脸区域使其保持全分辨率；Grow Sampler 从小尺寸视频开始采样、中途放大并在最终尺寸完成。在 RTX 5090 上测试的采样时间加速比为 1.70x–2.39x。通过 git clone 安装到 custom_nodes，需支持 MiniMax-H3 的 ComfyUI 版本（测试于 0.49.0）。作者声明属实验性质，在小人脸、快速运动与小文字上弱于原生 H3。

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

- 中间块 token 合并，采样加速 1.70x–2.39x，无需训练
- 内置 22 KB 线性探针检测人脸区域并保留原生 token
- Grow Sampler 单次运行内从小尺寸放大到最终尺寸
- live_metrics 面板实时显示 token 分布与每步耗时

## 适用场景

- 在 2048x1152 生成 MiniMax-H3 视频时缩短采样时间
- 配合 turbo LoRA 与少量步数快速出片
- 需要人脸区域保持细节的视频生成

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Two ComfyUI nodes that work alone or together:
> L7: - **Token Hourglass** makes the middle of MiniMax-H3 work on fewer, larger tokens, while the start and the end keep 

## 星数曲线

```mermaid
xychart-beta
    title "alisson-anjos/ComfyUI-H3-Hourglass 星数(近 5 点)"
    x-axis ["2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1 --> 101
    line [9, 71, 85, 93, 93]
```

2026-12-28 9 → 2027-01-02 93（+84）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `6f02522bac3f` · [字段定义](../../DATASET.md)*
