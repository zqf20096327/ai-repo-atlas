# storyicon/comfyui_segment_anything

⭐ 1,126 · Python · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/storyicon/comfyui_segment_anything) · 个人维护

**ComfyUI 节点：用语义文本描述分割图像任意元素**

基于 GroundingDINO 与 SAM 的 ComfyUI 自定义节点，是 sd-webui-segment-anything 的 ComfyUI 移植版，当前仅实现其核心功能，作者声明与原项目在相同输入下输出一致。用户以语义字符串指定目标，节点执行分割。安装需通过 pip 安装 requirements.txt 依赖；BERT、GroundingDINO、SAM 系列模型在使用时自动下载，也可按表格手动放置到 ComfyUI 目录，支持代理环境变量加速下载。提供从 39MB 的 mobile_sam 到约 2.5GB 的多个模型规格可选。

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

- 用语义字符串指定并分割图像中的元素
- 基于 GroundingDINO + SAM，与 sd-webui 版输出一致
- 模型支持自动下载，也可手动放置
- 提供 mobile_sam 到 sam_vit_h 等多种模型规格

## 适用场景

- 在 ComfyUI 工作流中按文字描述抠出图像局部
- 为局部重绘（inpainting）生成遮罩
- 利用 mobile_sam 降低分割环节的资源占用

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: This project is a ComfyUI version of
> L8: I have ensured consistency with `sd-webui-segment-anything` in terms of output when given the same input.

## 星数曲线

```mermaid
xychart-beta
    title "storyicon/comfyui_segment_anything 星数(近 4 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-31", "2027-01-02"]
    y-axis "stars" 1121 --> 1127
    line [1122, 1123, 1126, 1126]
```

2026-12-21 1,122 → 2027-01-02 1,126（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ea5c45795250` · [字段定义](../../DATASET.md)*
