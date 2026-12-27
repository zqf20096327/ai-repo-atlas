# wiltodelta/remove-ai-watermarks

⭐ 6,874 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/wiltodelta/remove-ai-watermarks) · [官网](https://raiw.cc) · 个人维护

**检测并移除图片/视频/音频/文本中的 AI 水印与溯源元数据**

以 Python 库、CLI 与 agent skill 形式提供的 AI 溯源信号处理工具：identify 读取文件输出溯源判定，metadata 子命令检查或剥离 C2PA/AIGC 等元数据，visible 子命令移除已注册的可见 AI 标记，另有音频水印检测（AudioSeal/WavMark 等）与基于扩散模型的隐形水印去除（需 CUDA GPU）。覆盖视频批量处理与多类可见标记识别。声明为研究项目，仅供用户自有内容使用，不面向第三方付费内容水印；本地不含 SynthID 像素检测器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- identify 命令只读检测溯源信号，不改写文件
- 覆盖图像、视频、音频、文本四类载体的元数据剥离
- 支持 Wan 2.1 等扩散重生成路径去除隐形水印（CUDA/MPS）
- 同一代码以 Python 库、CLI 与 agent skill 三种形态提供

## 适用场景

- 检查自己生成图片的来源与嵌入的生成参数
- 去除自有图片/视频上的可见 AI 标记与 AI 元数据
- 批量清理视频目录中的可见标记与元数据
- 把清理流程接入 n8n 表单或本地 agent 技能

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: Check provenance and remove AI watermarks from images, video, audio, and text you generated or edited.
> L7: - Check where an image came from with `identify`. It reads the file without changing it.
> L107: |Regenerate an image to disrupt invisible watermarks|`invisible`|Required (CUDA)|

## 星数曲线

```mermaid
xychart-beta
    title "wiltodelta/remove-ai-watermarks 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 6528 --> 6896
    line [6558, 6570, 6584, 6601, 6618, 6633, 6650, 6655, 6665, 6671, 6696, 6713, 6725, 6753, 6765, 6777, 6780, 6786, 6793, 6800, 6805, 6814, 6828, 6846, 6851, 6856, 6866]
```

2026-11-28 6,558 → 2026-12-27 6,866（+308）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 low · 依据 README sha `d82794e1b6e3` · [字段定义](../../DATASET.md)*
