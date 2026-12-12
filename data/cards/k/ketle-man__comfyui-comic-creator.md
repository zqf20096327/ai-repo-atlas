# ketle-man/comfyui-comic-creator

⭐ 35 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**基于 ComfyUI 的漫画页面制作 SPA：分格排版到导出一体化**

运行在 ComfyUI 之上的漫画页面制作单页应用，以自定义节点形式分发。按作品（页面组）管理页面，支持从模板创建分格、在格内放置图像/对话框/文本/图形/3D 姿态，导出 JPEG/PNG/WebP/SVG/PDF/EPUB（离线可用，jsPDF/JSZip 随附）。关键机制包括基于图层的 Canvas 图像编辑器、SVG 模板导入向导、PSD 读写、VRM/GLB 3D 姿态编辑器（连携 comfyui-vrm-pose-editor）、字体管理、脚本管理与 Generate（I2I/T2I）生成连携。限制：需在 ComfyUI 环境中运行；部分功能标注为实验性。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图层图像编辑器支持 SVG 模板导入、分格分割/变形与 PSD 读写
- 导出 JPEG/PNG/WebP/SVG/PDF/EPUB，jsPDF/JSZip 随附可离线输出
- 3D 姿态编辑器支持 VRM/GLB/GLTF 模型、SAM3D 姿态估计与关键帧时间线
- Generate 连携支持按页面/单格配置 Positive/Negative 的 I2I/T2I 生成

## 适用场景

- 用模板快速分格排版，制作可导出 EPUB/PDF 的漫画页面
- 在分格中生成 AI 图像后用图层工具编辑并加对话框文字
- 用 VRM 模型摆姿态渲染成漫画插图素材
- 管理作品脚本并将台词一键填入分格文本

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L39: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 6 点)"
    x-axis ["2026-11-13", "2026-11-19", "2026-11-22", "2026-11-26", "2026-12-10", "2026-12-12"]
    y-axis "stars" 29 --> 36
    line [30, 31, 32, 33, 35, 35]
```

2026-11-13 30 → 2026-12-12 35（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `939e109c9156` · [字段定义](../../DATASET.md)*
