# ketle-man/comfyui-comic-creator

⭐ 33 · JavaScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**基于 ComfyUI 的漫画页面制作工具：分格排版+图像编辑+AI 生成**

以 ComfyUI 自定义节点形式运行的漫画页面制作单页应用：支持作品/页面管理、模板分格（SVG 导入或画线分割向导）、图层式图像编辑、气泡与文字排版、字体管理、脚本管理与 3D 姿态摆 pose；AI 部分通过 ComfyUI Workflow 串联实现 I2I/T2I 生成、Inpaint/Outpaint 与基于 SAM3 的分割抠图。可输出 JPEG/PNG/WebP/SVG/PDF/EPUB。运行依赖 ComfyUI 本体，面向漫画创作者。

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

- 图层式编辑器：分格分割/变形、气泡、竖排文字、矢量绘图、笔压响应画笔与蒙版
- Generate 联动按页面/单格分别设定 Positive/Negative 提示词执行 I2I/T2I 生成
- PSD 读写保留图层结构，输出 JPEG/PNG/WebP/SVG/PDF/EPUB 并嵌入元数据
- VRM/GLB 3D 姿态编辑与 SAM3D 人物姿态估计、SAM3 分割抠图

## 适用场景

- 从分格模板到成稿一条龙制作漫画页面并导出 EPUB/PDF
- 在编辑器内对单格图片做 I2I 生成或 Outpaint 扩图
- 把 VRM 模型摆 pose 后烧录进漫画格
- 导入 PSD/分格 SVG 模板继续排版编辑

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L38: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 5 点)"
    x-axis ["2026-11-10", "2026-11-19", "2026-11-22", "2026-11-26", "2026-12-09"]
    y-axis "stars" 29 --> 34
    line [30, 31, 32, 33, 33]
```

2026-11-10 30 → 2026-12-09 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `debe83046d1d` · [字段定义](../../DATASET.md)*
