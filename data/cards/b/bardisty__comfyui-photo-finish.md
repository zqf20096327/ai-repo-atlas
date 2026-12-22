# bardisty/comfyui-photo-finish

⭐ 9 · Python · GPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/bardisty/comfyui-photo-finish) · [官网](https://registry.comfy.org/nodes/photo-finish) · 个人维护

**老照片修复与摄影级润饰的 ComfyUI 自定义节点包**

面向 ComfyUI 的自定义节点集：Smart 系列节点先测量每张图像，再自适应调整色彩平衡、色调、饱和度、光晕与胶片颗粒；修复节点支持透视校正、为 Fibo 2 生成结构化编辑提示词、保留原扫描件的细节与仅色彩迁移，并做人脸一致性校验；管线节点提供文件夹批量处理、交互式审批门、条件开关与 Web 导出。安装走 ComfyUI-Manager 或手动 clone，部分工作流需额外模型权重或 Anthropic API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Smart 节点先测量图像再自适应调色，节点上直接显示测量与修改报告
- Color Only 在 AI 修复/上色下保留原始扫描的面部与细节，可仅对损伤区域取修复结果
- Face Identity Check 逐脸比对相似度分数，QA Gate 按阈值自动批准或转人工审查
- 文件夹批量修复工作流与 Web 导出（静态图、MP4、海报帧、JSON 清单）

## 适用场景

- 批量修复老照片扫描件并自动筛选需人工复核的结果
- 给 AI 生成的图像添加胶片颗粒、光晕等摄影质感
- 校正手机拍摄的带玻璃相框照片的透视
- 上色/修复时保留原照中人物面部特征

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L10: Photo Finish is a ComfyUI custom node pack for restoring old photographs and giving scans or AI renders a natural p
> L12: Grading nodes shouldn't need re-tuning for every photo, and AI restoration shouldn't turn real people into stranger
> L22: Search for **Photo Finish** in ComfyUI-Manager, install it, and restart ComfyUI.

## 星数曲线

```mermaid
xychart-beta
    title "bardisty/comfyui-photo-finish 星数(近 5 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-22"]
    y-axis "stars" 2 --> 10
    line [3, 7, 8, 9, 9]
```

2026-12-12 3 → 2026-12-22 9（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `603f794b1f47` · [字段定义](../../DATASET.md)*
