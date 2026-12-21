# BetaVersionHQ/beta-version-silhouette-studio

⭐ 4 · JavaScript · MIT · 推送 2026-11-17 · [GitHub](https://github.com/BetaVersionHQ/beta-version-silhouette-studio) · 组织维护

**让 AI 编码助手把故事变成配音剪影动画电影的工具包**

一个以代码形式组织的剪影动画制作工具包：用户在一个 Python 文件中写故事（台词、情绪、标记），工具包用本地 Kokoro-82M 配音，以 three.js 布景生成发光眼睛的剪影角色，自动剪辑镜头、程序化配乐与音效，渲染前经 QA 门检查，最终用浏览器 GPU 或 CPU 输出 30fps 的 mp4。支持 16:9（最长 5 分钟）与 9:16（最长 2 分钟）两种格式。可通过 Claude Code、Codex CLI、Gemini CLI 等编码助手按 AGENTS.md 操作，也可直接用三条终端命令运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kokoro-82M 本地配音，无付费 API、无云端依赖
- three.js 剪影布景与自动镜头剪辑，支持 16:9/9:16 双格式
- 渲染前 QA 门检查（脚部、墙面、速度、构图、日期、语音）
- 按 GPU/ANYGPU/CPU 三档自动检测渲染层级

## 适用场景

- 把写好的故事生成为 YouTube 上的 16:9 动画短片
- 制作 9:16 的 Shorts/Reels/TikTok 竖屏动画
- 无编程经验时让 AI 编码助手代为搭建和运行制作流程

## 场景标签

`语音合成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L45: A small film studio in code. You write the story in one Python file (lines, emotions, marks, date chips). The kit t
> L61: Needs Python 3.10+, Node 18+ and ffmpeg on PATH. Details and troubleshooting: SETUP.md.
> L65: Any coding agent that can run commands on your computer works: it reads AGENTS.md

## 星数曲线

```mermaid
xychart-beta
    title "BetaVersionHQ/beta-version-silhouette-studio 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-19", "2026-12-21"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-02 3 → 2026-12-21 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `e308214f8aa4` · [字段定义](../../DATASET.md)*
