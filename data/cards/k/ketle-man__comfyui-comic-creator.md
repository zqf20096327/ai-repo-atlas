# ketle-man/comfyui-comic-creator

⭐ 38 · JavaScript · MIT · 推送 2026-12-20 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**基于 ComfyUI 的漫画页面制作 SPA：图层编辑+AI 生图**

运行在 ComfyUI 之上的单页应用，以 ComfyUI custom node 形式分发。以作品（页面组）为单位管理页面，支持从模板创建分格，在格内放置图像、对话框、文本、图形与 3D 姿态，输出 JPEG/PNG/WebP/SVG/PDF/EPUB。功能覆盖图层编辑器、字体管理、脚本管理，以及通过 Generate 連携调用 Workflow Studio 执行 I2I/T2I 图像生成（Nanobanana）；另有 3D 姿态编辑、SAM3 分割遮罩、OCR 文本回填等与 AI 相关的环节。面向漫画制作者，将制作流程集中在一个节点内完成。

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

- 图层编辑器与分格模板（SVG 导入/向导绘制）一站式管理漫画页面
- Generate 連携支持 I2I/T2I 生成，按页面/分格独立设置提示词
- PSD 读取与写出、SVG 矢量导出支持外部软件再编辑
- VRM/GLB 3D 姿态摆放与 SAM3D 姿态估计、SAM3 遮罩工具

## 适用场景

- 在浏览器中完成漫画页排版、分格与文字配置
- 用 AI 生图对分格图像做图生图/文生图改稿
- 导出 PDF/EPUB 等多页格式并内嵌元数据

## 场景标签

`图像生成` `OCR` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L39: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経
> L34: - **3D ポーズ** — VRM/GLB/GLTF モデルをコマ内に配置してポーズを付け画像に焼き込み。comfyui-vrm-pose-editor の `model/` フォルダに置いたモデルは既定モデルとして自動で読み込

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 6 点)"
    x-axis ["2026-11-22", "2026-11-26", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 31 --> 39
    line [32, 33, 35, 36, 38, 38]
```

2026-11-22 32 → 2026-12-21 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d869f96ced4c` · [字段定义](../../DATASET.md)*
