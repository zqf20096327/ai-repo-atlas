# MadJokerAI/Kexvyn

⭐ 3 · Python · GPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/MadJokerAI/Kexvyn) · 个人维护

**面向 AI 生成内容的 Windows/Mac/Linux 视频图片后期与分享工具**

为 AI 生成的图片和视频提供后期处理与分享流程的桌面应用（PySide6）：加 logo/文字、调色与音频、清理或改写元数据、时间线合并剪辑与转场，并带图库管理 ComfyUI 输出。关键机制：读取 ComfyUI 文件内嵌的提示词与 workflow、监听输出文件夹、可把 workflow 回传 ComfyUI 重新生成（实验性）。安装包未签名，Mac/Linux 版本最新、测试较少。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 ComfyUI 文件中的提示词、负面提示词与 workflow 并可搜索
- RIFE 补帧（显卡）或 FFmpeg 补帧（CPU）与无缝剪辑
- Share 生成去除提示词/workflow 等隐藏数据的分享副本，应用本身不上传文件
- 跨平台安装包：Windows Setup、macOS dmg（M1+）、Linux AppImage

## 适用场景

- 给 AI 生成的视频加 logo、字幕并批量导出
- 整理 ComfyUI 输出文件夹并按提示词检索素材
- 分享前清理文件中的提示词与 workflow 等隐藏信息
- 修改提示词或 seed 后回传 ComfyUI 重新生成

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L9: **Made for AI-created content.** For now, Kexvyn is built for people who make pictures and clips with AI,
> L10: especially **ComfyUI** users. The Gallery reads the prompts saved inside ComfyUI files, and the Feed page watches
> L130: **Generate again with ComfyUI** (experimental, off at first: turn it on in Settings, under ComfyUI)

## 星数曲线

```mermaid
xychart-beta
    title "MadJokerAI/Kexvyn 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `d541dce0d381` · [字段定义](../../DATASET.md)*
