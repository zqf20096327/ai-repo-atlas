# ketle-man/comfyui-comic-creator

⭐ 39 · JavaScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**基于 ComfyUI 的漫画页制作 SPA：分镜、编辑、AI 生图一站式**

运行在 ComfyUI 之上的单页应用（以 custom node 形式分发），面向漫画制作者。核心机制包括：按作品（页面组）管理页面、SVG 导入或向导绘制生成分镜模板、图层式图像编辑（Canvas 2D）、对话框/文字/形状/3D 姿态（VRM/GLB 模型）排版、PSD 读写，以及通过 Generate 按钮对页面、分镜或选区执行 I2I/T2I 生成并回填画布。输出支持 JPEG/PNG/WebP/SVG/PDF/EPUB，库文件随包内置于离线使用。AI 生成部分依赖 ComfyUI 侧的 Workflow Studio 配合。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分镜模板：支持 Inkscape/Illustrator/Affinity 等软件导出的 SVG 导入，或可视化画线分割分镜
- 图层式图像编辑器：裁剪/扩展、绘制、填色、蒙版、滤镜，支持 PSD 分层读写
- Generate 串联：页面/分镜/图层三种粒度的 I2I/T2I 生成与批量替换
- 3D 姿态与 3D 文字：VRM/GLB 模型摆姿（含 SAM 3D 人物姿态估计）与 Three.js 立体文字

## 适用场景

- 在 ComfyUI 工作流里直接排版、生成并导出漫画页
- 用模板和向导快速做分镜并填入 AI 生成图像
- 把带图层的画布导出为 PDF/EPUB 或可再编辑的 SVG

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `d57b5cb14393` · [字段定义](../../DATASET.md)*
