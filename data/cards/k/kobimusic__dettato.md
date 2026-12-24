# kobimusic/dettato

⭐ 584 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/kobimusic/dettato) · [官网](https://huggingface.co/collections/kobimusic/dettato) · 个人维护

**给音频录音生成多乐器 MIDI 文件的转写模型包**

KobiMusic 的 dettato 是音频到 MIDI 的转写工具：输入录音，输出按乐器分轨并含鼓轨的 MIDI 文件。由四个模型串联：转写器识别 88 键音符，证据修复器修正起止与漏检，分组器把音符归入乐器轨，鼓模型写鼓点。权重经 Hugging Face Hub 首次使用时下载，支持 CLI 与 Python API，权重与代码均为 Apache-2.0。训练数据为合成录音与 CC 数据集。限制包括乐器轨分配可能出错、音符不量化到节拍。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四模型流水线：转写、证据修复、乐器分组、鼓点生成，共 28.1M 参数
- 在九个公开基准上报告 composite F1 59.2，各阶段可单独使用
- 自动使用 CUDA/MPS/CPU，支持递归处理文件夹并保留目录结构
- 可通过 DETTATO_WEIGHTS 环境变量离线加载权重

## 适用场景

- 把歌曲录音转成按乐器分轨的 MIDI 文件
- 批量转写文件夹中的音频并保留目录结构
- 用 Python API 将转写功能接入自己的音频处理流程

## 场景标签

 · 领域:音频/音乐信息检索

## 证据(README 行号)

> L11: KobiMusic's **dettato** is an audio to MIDI transcriber. You give it a recording and it writes a MIDI file, with on
> L17: dettato is four models in a chain. The transcriber (15.3M parameters) finds the notes. The evidence repairer (4.9M)

## 星数曲线

```mermaid
xychart-beta
    title "kobimusic/dettato 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 265 --> 613
    line [294, 327, 349, 361, 371, 376, 383, 392, 396, 402, 407, 413, 424, 430, 434, 439, 447, 453, 454, 460, 469, 476, 481, 484, 558, 584]
```

2026-11-25 294 → 2026-12-24 584（+290）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `23ed37080307` · [字段定义](../../DATASET.md)*
