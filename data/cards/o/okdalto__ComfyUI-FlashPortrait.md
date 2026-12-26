# okdalto/ComfyUI-FlashPortrait

⭐ 25 · Python · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/okdalto/ComfyUI-FlashPortrait) · [官网](https://registry.comfy.org/publishers/seonghyeon/nodes/ComfyUI-FlashPortrait) · 个人维护 · 中文 README

**让 ComfyUI 用户用参考图+驱动视频生成长时长人像动画的节点包**

将 FlashPortrait 移植为 ComfyUI 自定义节点的插件包，基于 Wan2.1 I2V 14B 模型：参考图提供身份，驱动视频提供动作与表情，长视频以重叠窗口方式分块处理，输出与驱动同步的动画帧。提供模型加载、特征提取、采样三个节点及示例工作流 JSON。需在 ComfyUI 环境内安装，bf16 加载全部模型约需 40 GB 显存，模型文件约 140 GB；未包含原论文的 Adaptive Latent Prediction 加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 参考图定身份、驱动视频定动作的人像动画生成
- 重叠窗口机制处理长视频（context_size/context_overlap）
- 三种 GPU 显存模式（default/sequential_cpu_offload/float8 量化）
- 首次运行自动下载缺失模型，也可手动放置

## 适用场景

- 在 ComfyUI 中用一张人像图和一段驱动视频生成 singing/talking 动画
- 结合现有 ComfyUI 工作流做人像视频合成
- 社区想复现 FlashPortrait 推理效果

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: ComfyUI nodes for FlashPortrait: long portrait animation driven by a video, built on Wan2.1.
> L9: A reference image gives the identity and a driving video gives the motion and expression. Long videos are processed 
> L22: Restart ComfyUI. The nodes are in the **FlashPortrait** category. Run `pip` in the Python environment ComfyUI uses.

## 星数曲线

```mermaid
xychart-beta
    title "okdalto/ComfyUI-FlashPortrait 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-12-25 25 → 2026-12-26 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `04c0770eb0b2` · [字段定义](../../DATASET.md)*
