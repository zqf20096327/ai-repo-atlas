# ALNassrME/FamilyFilm

⭐ 3 · Python · MIT · 推送 2026-12-01 · [GitHub](https://github.com/ALNassrME/FamilyFilm) · [官网](https://github.com/ALNassrME/FamilyFilm/releases/latest) · 个人维护

**家庭观影过滤工具：Claude 审片并生成无损剪辑版**

Windows 桌面程序（单文件 exe，免安装），将影片交给 Claude 分析场景画面与字幕，生成含截图、起止时间、严重度与描述的分镜报告（不当场景、暴力、不良语言、提示类），用户勾选后以无损方式（4K/HDR10/Dolby Vision 保留）生成删除所选场景的 MKV 副本；另支持字幕翻译与净化。需自备 Anthropic API key 或 Claude Pro/Max 订阅，长片审阅估算 3–6 美元；首次运行自动下载 ffmpeg，密钥经 Windows DPAPI 加密存储。AI 可能漏判或误判，需人工核对报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- Claude 审片报告：截图、到秒的起止时间、严重度与描述
- 无损剪辑副本：4K/HDR10/Dolby Vision 与全部音轨保留，原文件不改动
- 字幕翻译（默认现代标准阿拉伯语）与不良用词净化
- 25 种界面语言（含阿拉伯语/乌尔都语/波斯语从右向左支持）

## 适用场景

- 观看前移除影片中的不当场景、暴力与不良语言
- 把影片字幕翻译成家庭语言并做亲子净化
- 不重编码地无损生成家庭友好版电影副本

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L6: A Windows program that reviews a movie with Claude AI, shows a clear report of the scenes that may not
> L28: 1. **Reviews the whole movie with Claude** (Anthropic's AI): Claude looks at pictures of the scenes and reads
> L33: 3. **Makes a new copy of the movie** without the scenes you choose. The picture and sound are copied as they

## 星数曲线

```mermaid
xychart-beta
    title "ALNassrME/FamilyFilm 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-20"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-20 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7d735f778372` · [字段定义](../../DATASET.md)*
