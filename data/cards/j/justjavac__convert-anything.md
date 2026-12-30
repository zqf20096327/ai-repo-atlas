# justjavac/convert-anything

⭐ 14 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/justjavac/convert-anything) · 个人维护 · 中文 README

**给 AI Agent 用的本地文件格式转换技能：98 类格式互转、不上传**

一个面向 AI Agent 的格式转换 Skill：识别 1,631 种输入格式名（扩展名、编解码、容器、别名），路由到 386 种规范输出格式，经 248 个转换器执行，支持多步中间格式链接（96.2% 有序格式对可达）。用户以自然语言描述转换需求，Agent 负责检测输入、规划转换链、执行并验证结果。全部在本地运行，不联网上传。依赖 Python 3.10+，核心外部依赖为 Pillow 与 ffmpeg；OCR、PDF 渲染、HEIC 等为可选依赖，由 doctor 命令检测并给出平台安装提示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 1,631 种可识别输入格式，386 种规范输出，9,915 条直接转换对
- 跨域桥接：文本→图像/PDF、PDF→图像、视频→音频/GIF、OCR 等
- 跨平台运行于 Windows/macOS/Linux，自动定位 ffmpeg/Tesseract 并支持 CJK 字体
- 通过 npx skills add 或 install.py 安装到 workbuddy/claude-code/codex/cursor 等 Agent

## 适用场景

- 把 SVG 批量转成指定尺寸的 PNG 并保留透明背景
- 从视频提取音轨为 mp3 或生成波形图
- 批量把目录下的 CSV 转 JSON 且保留子目录结构
- 从 PDF/DOCX/EPUB 等文档提取纯文本

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L12:  Any format → any format. A format-conversion Skill for AI Agents.
> L14:  Recognizes 1,631 formats, extensions and container names across text, images, audio, video and archives, and route
> L96: Skills use progressive loading: the Agent sees only `SKILL.md` metadata first,

## 星数曲线

```mermaid
xychart-beta
    title "justjavac/convert-anything 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-30"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-10 14 → 2026-12-30 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `f7570c5a56c4` · [字段定义](../../DATASET.md)*
