# justjavac/convert-anything

⭐ 14 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/justjavac/convert-anything) · 个人维护 · 中文 README

**面向 AI Agent 的本地文件格式转换技能：1000+ 输入→98 种输出**

以 Skill 形式分发的本地格式转换工具：识别 1,000+ 输入格式名，路由到 98 种规范输出格式（27 个转换器），覆盖文本/图像/音频/视频/文档/字幕/压缩包，必要时自动链接中间格式。Agent 通过自然语言触发，流程为检测→路由→转换→校验输出。本地运行、不上传数据；不内置语音识别或合成模型。支持 Windows/macOS/Linux，可通过 npx 或 install.py 安装到多种 Agent 的 skills 目录，另提供独立 CLI 与 Python API。跨域转换可能经过有损中间步骤，实际解码依赖 Pillow/ffmpeg 等本地依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,000+ 输入格式别名归一化到 98 种规范输出格式、27 个转换器
- 跨域桥接：文本→图像/PDF、PDF→图像、视频→音频/GIF、音频→波形、目录↔压缩包
- doctor 命令检查依赖并按平台给出 winget/brew/apt 安装命令
- 支持 Claude Code、Codex、Cursor、workbuddy 等 Agent 的 skills 目录安装

## 适用场景

- 在 Claude Code 等编码 Agent 里用自然语言转换项目内文件格式
- 批量把 CSV 转 JSON 并保留目录结构
- 从视频提取音轨或生成波形图、GIF

## 场景标签

 · 领域:开发工具/文件处理

## 证据(README 行号)

> L12:  Any format → any format. A format-conversion Skill for AI Agents.
> L37: - **Recognition scope**: 1,000+ real extensions, codec names and container formats (including ffmpeg demuxer names)
> L198: - No speech synthesis or recognition models are included; archive extraction rejects path traversal and never exec

## 星数曲线

```mermaid
xychart-beta
    title "justjavac/convert-anything 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2026-12-11 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `2bbd98d90caf` · [字段定义](../../DATASET.md)*
