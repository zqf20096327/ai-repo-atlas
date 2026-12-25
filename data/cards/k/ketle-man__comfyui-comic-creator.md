# ketle-man/comfyui-comic-creator

⭐ 39 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**基于 ComfyUI 的漫画页面制作工具：分格排版、图层编辑与 AI 生成**

运行在 ComfyUI 之上的单页应用形态漫画制作节点，按作品（页面组）管理页面，支持从模板创建分格并在格内放置图像、对话气泡、文本、图形与 3D 姿态，输出 JPEG/PNG/WebP/SVG/PDF/EPUB。功能涵盖基于图层的图像编辑器、字体管理、脚本管理、网点/集中线等漫画效果、PSD 读写、数位板笔压支持，以及通过 Nanobanana 与 Workflow Studio 的 I2I/T2I 生成联动。面向漫画创作者，需在 ComfyUI 环境中运行。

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

- 图层编辑器与分格模板（SVG 导入/向导划线分割）
- 对话气泡、竖排文本（禁则处理）、字体与脚本管理
- VRM/GLTF 3D 姿态摆放与 SAM 3D 姿态估计
- I2I/T2I 生成联动（Generate/Workflow Studio）与漫画效果工具

## 适用场景

- 用模板快速排版漫画页并在格内配置图像与台词
- 在编辑器内直接调用图生图/文生图修改分格画面
- 用 3D 姿态模型摆姿势生成参考图并烧录到分格
- 导出多页 PDF/EPUB 电子漫画

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L39: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経
> L47: - **Select / Text / 3D Text / Draw / Shape / Fill / Mask / Blur / Filter / BG Remove / Upscale** の各ツール（Select ツールはキ

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25"]
    y-axis "stars" 32 --> 40
    line [33, 35, 36, 38, 39, 39]
```

2026-11-26 33 → 2026-12-25 39（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `66631ddde91e` · [字段定义](../../DATASET.md)*
