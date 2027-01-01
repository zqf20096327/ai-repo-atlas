# ketle-man/comfyui-comic-creator

⭐ 40 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ketle-man/comfyui-comic-creator) · 个人维护

**ComfyUI 上的漫画页面制作 SPA：分层编辑、字体与脚本管理**

运行在 ComfyUI 之上的漫画页面制作单页应用（自定义节点）：以作品为单位管理页面，支持从模板创建页面并在分格中放置图片、对话框、文本、图形与 3D 姿态，可导出 JPEG/PNG/WebP/SVG/PDF/EPUB。内置分层图像编辑器、字体管理、脚本管理、PSD 读取/导出、3D 姿态与 3D 文字工具，并通过 Generate 按钮调用 Workflow Studio 执行 I2I/T2I 生成（Nanobanana 等工作流）。运行依赖 ComfyUI 本体；定位为在一套工具内完成漫画制作流程。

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

- 分层图像编辑器：布局/Image 双标签，支持分格分割、变形、遮罩、笔压压感
- 导出 JPEG/PNG/WebP/SVG/PDF/EPUB，SVG 导出保留矢量与字体嵌入，库文件随附支持离线导出
- PSD 文件按图层读取与导出，恢复透明度/混合模式/可见性
- 3D 姿态：VRM/GLB/GLTF 模型摆姿烘焙，支持 SAM3D 人物姿态估计与 VRM Pose Studio 联动

## 适用场景

- 在浏览器中完成漫画页的分格排版、对话框与文字排版
- 读取 PSD 分层文件进行再编辑并按图层导出
- 结合 ComfyUI 工作流对分格图像做 I2I/T2I 生成与 Inpaint 修正
- 用 VRM 模型生成 3D 姿态参考并烧录到页面图像

## 场景标签

`图像生成` `图像视频处理` · 领域:内容生成

## 证据(README 行号)

> L5: ComfyUI 上で動作するマンガページ作成 SPA（シングルページアプリケーション）です。作品（ページグループ）単位でページを管理し、テンプレートからページを作成してコマに画像・フキダシ・テキスト・図形・3D ポーズを配置し、JP
> L39: - **Generate 連携**（旧 I2I 連携） — 「Generate」ボタンから、選択画像・ページ全体・コマ単位（プロンプトタブで選択）の3対象を切り替えられるモーダルを開き、その場で Workflow Studio 経

## 星数曲线

```mermaid
xychart-beta
    title "ketle-man/comfyui-comic-creator 星数(近 7 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 32 --> 41
    line [33, 35, 36, 38, 39, 40, 40]
```

2026-12-02 33 → 2027-01-01 40（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `57176d7a7dc0` · [字段定义](../../DATASET.md)*
