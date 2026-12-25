# RongpengGong/Taionis-image-AI

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/RongpengGong/Taionis-image-AI) · 个人维护 · 中文 README

**科研人员把位图示意图重绘为可编辑 Illustrator 矢量图的 AI 技能**

以 Claude Code/Codex/DeepSeek Harness 技能形式分发的本地工具：智能体读图（或用 macOS Vision 本机 OCR + 颜色分割生成结构化报告），配合 probe 测量脚本量取配色与坐标，经 figkit 生成 SVG 片段，由 ai_session.py 在 macOS Illustrator 中逐面板创建原生对象（贝塞尔路径、可编辑文字、渐变、复合路径）。支持 1–24 个虚拟光标分区绘制、逐对象原地修正、面板级比对打分。仅支持 macOS + Illustrator，全程不自动保存用户文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多智能体适配：Claude Code、Codex、DeepSeek Harness 一条命令装好
- 纯文本模型路径：本机 describe OCR + probe 测量替代识图
- 多光标（1–24）分区绘制与录屏，逐对象原地修正
- figkit 提供热图、柱状图、弦图条带等科研图元素

## 适用场景

- 把论文或 PPT 里的示意图改成可编辑矢量图投稿
- 改标签换配色时不必从头手绘流程图
- 录制多光标绘制过程做演示视频

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7:  AI 智能体看懂图片，在你的 Illustrator 里一个对象一个对象地实时画出来：路径、复合路径、渐变、可编辑文字，全部是原生对象。不需要额外的识图 API，也不会自动保存你的文件。
> L74: * 一个能执行本地命令的智能体：Claude Code、Codex、DeepSeek Harness 等。模型能看图更好，不能看图也可以
> L144: * **平台**：目前只支持 macOS + Illustrator；智能体不限，能执行本地命令即可。

## 星数曲线

```mermaid
xychart-beta
    title "RongpengGong/Taionis-image-AI 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `5e3508e28070` · [字段定义](../../DATASET.md)*
