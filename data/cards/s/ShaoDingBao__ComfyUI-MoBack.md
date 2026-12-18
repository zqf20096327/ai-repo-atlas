# ShaoDingBao/ComfyUI-MoBack

⭐ 83 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/ShaoDingBao/ComfyUI-MoBack) · [官网](https://orange-3dv-team.github.io/MoBack/) · 组织维护

**给视频换背景并保光照一致性的 ComfyUI 节点包**

为 MoBack-Turbo 提供的官方 ComfyUI 自定义节点，实现 4 步、免蒙版的视频背景替换与前景重打光，基于 Wan2.2 与 Qwen3-VL。提供三种编辑模式：文本引导、背景参考图、关键帧编辑传播至全视频。提供 BF16/FP8 单文件权重与自动显存卸载，12–24 GB 显存 GPU 可运行，支持 Linux 与 Windows。权重需从 Hugging Face 或 ModelScope 另行下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免蒙版、免绿幕的 4 步视频背景替换与前景重打光
- 单节点含三种编辑模式：文本引导 / 背景参考图 / 关键帧传播
- FP8/BF16 单文件权重，12–24 GB GPU 可运行并自动显存卸载
- 5 个节点覆盖模型加载、视频编辑、锚帧提取与缓存清理

## 适用场景

- 给实拍视频替换背景而无需绿幕或手动抠像
- 用 1-3 张参考图把主体置入指定场景
- 编辑几帧后把修改传播到整段视频

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L7: **ComfyUI Custom Nodes for MoBack-Turbo**
> L24: - **Mask-Free Background Replacement & Relighting**: Replace video backgrounds in **4 steps** with consistent foreg
> L29: - **FP8 & BF16 Single-File Checkpoints**: Ready-to-use Scaled-FP8 checkpoints run on **12–24 GB GPUs** with automat

## 星数曲线

```mermaid
xychart-beta
    title "ShaoDingBao/ComfyUI-MoBack 星数(近 7 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 0 --> 90
    line [7, 15, 21, 32, 54, 63, 83]
```

2026-12-12 7 → 2026-12-18 83（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `fffe08a8a198` · [字段定义](../../DATASET.md)*
