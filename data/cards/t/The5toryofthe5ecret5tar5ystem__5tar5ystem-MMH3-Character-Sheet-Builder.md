# The5toryofthe5ecret5tar5ystem/5tar5ystem-MMH3-Character-Sheet-Builder

⭐ 23 · Python · GPL-3.0 · 推送 2026-12-01 · [GitHub](https://github.com/The5toryofthe5ecret5tar5ystem/5tar5ystem-MMH3-Character-Sheet-Builder) · 个人维护

**给 ComfyUI 用户的 MiniMax H3 角色三视图设定表生成节点包**

以 ComfyUI 自定义节点形式安装（任意命名的节点文件夹，需 ComfyUI 0.45+）。输入人物参考图/视频/音频并标注各自用途，勾选 15 种视角、13 种姿势、20 种表情组成单元格矩阵，逐格生成后合成带标注的设定表，同时保留每个单元格的逐帧结果并可重选帧、单格重掷种子。同一节点内含 H3-Image（默认，单帧约 16 MP，6 步 CFG 1）与 H3 视频（22 帧片段+生成音频）两个引擎，一键切换。需自行下载 6 个模型文件（含 21 GB 图像模型与 qwen3vl 文本编码器），支持人脸模糊、单元格间 latent 延续、预设，并可将成品导出为免训练的 RefMod 参考适配器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一节点支持 H3-Image（约 16 MP 静图）与 H3 视频两个引擎，切换无需重新连线
- 15 视角 × 13 姿势 × 20 表情的单元格矩阵，渲染前可在 Prompt 标签查看逐格文本
- 非身份参考的人脸模糊：自动/手动涂抹区域，作用于图片、视频参考帧与音频（静音替代）
- 导出为 ComfyUI-MiniMaxH3Mod RefMod（外观+语音），免训练

## 适用场景

- 从参考图为角色生成一张多视角多表情的合成设定表
- 为视频生成准备带外观与语音的 RefMod 参考适配器
- 对参考图中人脸/纹身/第二人做局部模糊后再参与生成

## 场景标签

`图像生成` `视频生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L14: **A character sheet builder for ComfyUI, now drawn by MiniMax-H3-Image.** Give it pictures of a
> L93: **Export it as a RefMod - appearance *and* voice.** ComfyUI-MiniMaxH3Mod
> L145: |Image model|`minimax_h3_image_pruned_int8_convrot.safetensors` (**21 GB**, the one the example workflow wires) or

## 星数曲线

```mermaid
xychart-beta
    title "The5toryofthe5ecret5tar5ystem/5tar5ystem-MMH3-Character-Sheet-Builder 星数(近 11 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-28", "2026-12-06", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-19", "2026-12-21"]
    y-axis "stars" 9 --> 24
    line [10, 11, 12, 13, 16, 19, 20, 21, 22, 23, 23]
```

2026-11-22 10 → 2026-12-21 23（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c2d483acb899` · [字段定义](../../DATASET.md)*
