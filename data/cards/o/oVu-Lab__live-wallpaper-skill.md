# oVu-Lab/live-wallpaper-skill

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/oVu-Lab/live-wallpaper-skill) · 个人维护 · 中文 README

**面向 AI Agent 的技能：把静态图片转成 4K 循环动态壁纸**

以 SKILL.md 与两个 Python 脚本形式分发的 Agent 技能，安装到 Claude Code/Codex/Cursor 等 coding agent 后，读取用户提供的静态图片，经 Google Flow CLI（omni-1.2-flash）生成 720p 动画、逐帧视觉 QA、FFmpeg 光流慢放与 1 秒循环交叉淡入，再通过免费 Colab T4 调用 Real-ESRGAN 上采样至 4K（3840×2160 或 2160×3840）。需本地安装 ffmpeg、opencv-python、numpy 及 gflow-cli、google-colab-cli；可选本地 GPU 回退（realesrgan-ncnn-vulkan）。MIT 许可，演示插图排除在外。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一条命令安装到 Antigravity/Claude Code/Codex/Cursor 等 coding agent
- 720p 动画生成 + 眼部/液体/末帧视觉 QA + FFmpeg 光流慢放 + 4K 环形交叉淡入的自动化流水线
- 免费 Colab T4 上 Real-ESRGAN 4K 上采样，支持 CUDA OOM 自动分块
- 自动输出 16:9 桌面与 9:16 手机两种比例

## 适用场景

- 把喜欢的插画或照片做成桌面/手机 4K 动态壁纸
- 无本地 GPU 时用免费 Colab 完成 4K 上采样
- 批量处理竖屏手机壁纸素材并平滑循环

## 场景标签

`视频生成` · 领域:内容生成

## 证据(README 行号)

> L3: **Drop a static image in a folder. Get a 4K looping live wallpaper back.**
> L22: Install the skill into your coding agent (Antigravity, Claude Code, Codex, Cursor, etc.):
> L34: That's it. It handles aspect ratio (`16:9` desktop or `9:16` phone), animation, visual QA, watermark cleanup, free 

## 星数曲线

```mermaid
xychart-beta
    title "oVu-Lab/live-wallpaper-skill 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `529a015061bd` · [字段定义](../../DATASET.md)*
