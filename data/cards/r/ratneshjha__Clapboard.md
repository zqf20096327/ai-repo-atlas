# ratneshjha/Clapboard

⭐ 87 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ratneshjha/Clapboard) · 个人维护

**把故事转化为分镜、剧照与 AI 视频片段的本地/云端电影制作应用**

运行在本机并通过浏览器打开的 Flask 应用，流程为：故事拆分为场景节拍→撰写对白（默认印地语）→生成剧照→生成 MiniMax H3 视频片段并拼接成片。通过角色照片与服装计划保持人物一致性，含 180 度轴线规则、连续性检查、风险评分、草稿预渲染、字幕 SRT 输出及导出 DaVinci Resolve 的 EDL。撰写端可离线（Ollama/llama.cpp），图像与视频可走本地 ComfyUI 或 fal.ai/Ideogram 云服务，因此强显卡为可选项；Windows 提供安装器，Mac/Linux 需从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 故事→节拍→对白→剧照→视频片段→成片的完整流水线
- 角色照片与服装计划保持人物与服装一致
- 撰写端支持 Ollama/llama.cpp 离线运行，渲染可走本地 ComfyUI 或云服务
- 风险评分、连续性检查与花费上限控制

## 适用场景

- 在没有强显卡的笔记本上用云服务把故事做成短片
- 离线用 Ollama 和 ComfyUI 全本地生成 AI 视频
- 导出 EDL 与镜头清单到 DaVinci Resolve 进行后期剪辑

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips (ComfyUI or fal.ai) -> one finished film.
> L21: Clapboard itself is a small app that runs on your computer and opens in your browser. The writer can be Ollama (off

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/Clapboard 星数(近 10 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 72 --> 88
    line [73, 77, 78, 79, 80, 81, 83, 84, 87, 87]
```

2026-12-21 73 → 2027-01-02 87（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2caca442d5cc` · [字段定义](../../DATASET.md)*
