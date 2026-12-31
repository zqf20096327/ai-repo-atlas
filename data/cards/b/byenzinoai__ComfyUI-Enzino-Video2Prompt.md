# byenzinoai/ComfyUI-Enzino-Video2Prompt

⭐ 13 · Python · 推送 2026-11-21 · [GitHub](https://github.com/byenzinoai/ComfyUI-Enzino-Video2Prompt) · 个人维护

**ComfyUI 节点：本地视觉模型把视频转写为 MiniMax H3 提示词**

一个 ComfyUI 自定义节点，读取视频片段，用本地运行的 Qwen3-VL 视觉模型分析镜头内容，输出 MiniMax H3 官方提示词格式的文本：镜头切换时间精确到毫秒，包含动作顺序、镜头运动、光线、氛围与声音。单条提示词对应最长 15 秒的 H3 视频，更长片段会被压缩到 15 秒或分窗处理。全部在本地运行，模型首次使用时下载到 ComfyUI 模型目录；安装需复制到 custom_nodes 并安装 requirements.txt。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取视频并生成 MiniMax H3 官方格式提示词，含毫秒级镜头切换时间
- 使用本地 Qwen3-VL/Qwen3.5 视觉模型，100% 本地运行
- 长视频自动压缩到 15 秒或按窗口切分
- 提供 Workflow JSON 与打包的 Guide/index.html 指南

## 适用场景

- 把已有视频逆向成可复现的分镜提示词
- 为 MiniMax H3 生成包含音景与音乐描述的完整提示词
- 在 ComfyUI 工作流中本地分析视频镜头

## 场景标签

`提示工程` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L3: A video in, a MiniMax H3 prompt out. One ComfyUI node watches a clip with a local Qwen vision model
> L5: light, mood and sound, in MiniMax's official H3 prompt format (shots with cut times,

## 星数曲线

```mermaid
xychart-beta
    title "byenzinoai/ComfyUI-Enzino-Video2Prompt 星数(近 10 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-12", "2026-12-14", "2026-12-26", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 14
    line [3, 5, 6, 10, 11, 12, 13, 12, 13, 13]
```

2026-12-02 3 → 2026-12-31 13（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-03 · 置信度 high · 依据 README sha `6f5fa19fd046` · [字段定义](../../DATASET.md)*
