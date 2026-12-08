# T8mars/Comfyui-Drama-3

⭐ 36 · Python · GPL-3.0 · 推送 2026-11-11 · [GitHub](https://github.com/T8mars/Comfyui-Drama-3) · [官网](https://huggingface.co/t8star/Drama-3-Comfy) · 个人维护

**给 ComfyUI 用户的本地 DRAMA-3 语音生成工作室与原生节点**

为 ComfyUI 提供 Fish Audio DRAMA-3 的原生节点集与本地语音创作工作室：上传参考音频建立角色声库，导入台词/长文本/SRT，生成多版本配音，支持导演修订、infill 区域编辑、导出 WAV/角色分轨/SRT。免训练的原生参考音色条件机制；Studio 默认开启静音生成自动重试；内容绑定指纹实现续作。提供作者打包的 Windows 完整包（含 Python 环境与依赖），ComfyUI 侧需 0.40.0+ 与 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 个原生 ComfyUI V3 节点与 19 个画布工作流，推理直接在 ComfyUI 内运行
- 版本化声音库：参考音频、自动本地转写、声卡快照与可移植声音包
- 导演修订与源绑定 revise/infill，生成替代 take 且保留区域外 PCM
- 交付支持 44.1/48 kHz、LUFS、角色分轨与 SRT 导出

## 适用场景

- 在 ComfyUI 工作流中直接生成多角色配音
- 上传参考音频克隆角色声线并按情绪/语速导演表演
- 导入 SRT 与长文本批量配音并导出分轨与字幕
- 跨机器迁移完整项目 ZIP 继续制作

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L5: A local voice creation studio and native ComfyUI nodes for Fish Audio DRAMA-3, by T8star. Built with Fish Audio.
> L76: **30 native V3 nodes**, standard `AUDIO`, and **19 canvas workflow JSONs**. Inference runs directly in ComfyUI with

## 星数曲线

```mermaid
xychart-beta
    title "T8mars/Comfyui-Drama-3 星数(近 9 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-15", "2026-11-26", "2026-12-03", "2026-12-04", "2026-12-08"]
    y-axis "stars" 22 --> 37
    line [23, 25, 28, 29, 30, 33, 35, 36, 36]
```

2026-11-08 23 → 2026-12-08 36（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `b0453a9e5b13` · [字段定义](../../DATASET.md)*
