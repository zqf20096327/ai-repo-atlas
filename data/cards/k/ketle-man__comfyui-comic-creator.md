# ketle-man/comfyui-comic-creator

⭐ 38 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**运行于 ComfyUI 的漫画页面制作 SPA：编辑、生成、排版一站完成**

作为 ComfyUI 自定义节点运行的单页应用，按作品（页面组）管理页面，支持从模板或向导创建分格，在格内放置图像、对话框、文字、图形与 3D 姿态，并可输出 JPEG/PNG/WebP/SVG/PDF/EPUB。功能涵盖分层图像编辑器、字体管理、脚本管理、OCR 文本插入、PSD 导入导出，以及经 Workflow Studio 的 I2I/T2I 生成与 Nanobanana AI 图像生成。依赖 ComfyUI 本体，部分 3D 姿态功能需另行安装 comfyui-vrm-pose-editor 及检测模型。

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

- 分层图像编辑器，支持 PSD 导入导出与矢量 SVG 再编辑输出
- 对话框、文字、分格分割、3D 姿态（VRM/GLB）等漫画排版工具
- Generate 联动支持按页/按格设置正负提示词的 I2I/T2I 生成
- 支持笔压感应绘图与 SAM3/SAM3D 分割、姿态估计

## 适用场景

- 在 ComfyUI 内完成从分格到成稿的漫画页面制作
- 用 AI 图像生成填充或重绘漫画分格
- 导入 PSD/编辑 SVG 模板后导出 PDF/EPUB 电子漫画

## 场景标签

`图像生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L39: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-26", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 31 --> 39
    line [32, 33, 35, 36, 38, 38]
```

2026-11-23 32 → 2026-12-22 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `fa814f644739` · [字段定义](../../DATASET.md)*
