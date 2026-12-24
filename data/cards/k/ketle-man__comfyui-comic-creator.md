# ketle-man/comfyui-comic-creator

⭐ 39 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**基于 ComfyUI 的漫画页面创作 SPA：图层编辑+AI 生图+脚本管理**

运行于 ComfyUI 之上的单页应用（自定义节点），面向漫画创作者：以作品为单位管理页面，从模板创建分格，在格内放置图片、对话框、文本、图形与 3D 姿态，导出 JPEG/PNG/WebP/SVG/PDF/EPUB。内置图层式图像编辑器（Image 标签页）、字体管理、AI 图像生成（Nanobanana）、脚本管理与 OCR 文本回填。与 ComfyUI-Workflow-Studio、comfyui-vrm-pose-editor 等其他节点协作实现 I2I/T2I 生成与 3D 姿态编辑。README 为日/英/中三语，未见安装命令章节。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图层式图像编辑：Select/Draw/Mask/PSD 读写、笔压支持
- 模板化分格与 SVG 导入（兼容 Inkscape/Illustrator 等输出）
- Generate 联动：按整页或单个分格执行 I2I/T2I 生成
- VRM/GLB 3D 姿态摆放与 SAM3D 人物姿态估计

## 适用场景

- 在 ComfyUI 工作流里排版并导出整本漫画页面
- 用 AI 生成替换分格图并进行图层化后期编辑
- 从脚本/OCR 结果自动填充分格文本

## 场景标签

`图像生成` `OCR` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L39: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-24"]
    y-axis "stars" 31 --> 40
    line [32, 33, 35, 36, 38, 39]
```

2026-11-25 32 → 2026-12-24 39（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `6af5b2ab8fd5` · [字段定义](../../DATASET.md)*
