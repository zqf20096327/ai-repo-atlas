# Fixed-Seed/Robin

⭐ 25 · Python · NOASSERTION · 推送 2026-11-18 · [GitHub](https://github.com/Fixed-Seed/Robin) · [官网](https://audiorobin.io) · 组织维护

**面向专业音频工作的开源语音合成模型：文本设计声音、换声、训练声音 LoRA**

Fixed Seed 发布的开源权重语音模型，共 3.58 B 参数（2.17 B planner 生成语音 token，1.41 B flow-matching decoder 合成音频），输出 48 kHz，支持英语与日语及一行混说。提供三种用法：按文本描述设计声音、将最长 45 秒的录音用另一声音重演（保留词语、时序与演绎）、用自己的语音数据训练专属声音 LoRA。随附 Python 包（命令行与浏览器应用）、LoRA 训练脚本与 ComfyUI 节点。NVIDIA GPU 上默认启用 CUDA graph 重放与 LoRA 权重合并以加速推理，可用环境变量关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3.58 B 参数：planner 生成 token + flow-matching decoder 合成 48 kHz 音频
- 文本描述设计声音、45 秒内录音换声、自训练声音 LoRA 三种能力
- 支持 [laughs]/[sigh] 等内联标记控制演绎，en/ja/mix 三种语言模式
- 附 7 个 ComfyUI 节点与两个官方工作流
- 数据集 prep 检查：剔除无转录/静音/过短片段并提示削波、低采样率等问题

## 适用场景

- 为影视视频生成 48 kHz 的旁白与配音
- 把已录好的台词用另一个声音重新演绎且保留时序与情感
- 用自己的录音训练一个可复用的专属声音 LoRA
- 在 ComfyUI 工作流中集成语音合成与声音训练节点

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L6: Zero-shot cloning is never good enough for studio work. That's why we trained Robin: an open-weights model built for
> L10: - 3.58 B parameters: a 2.17 B planner writes the speech as tokens, and a 1.41 B flow-matching decoder turns that pl
> L23: |`comfyui-robin/`|the ComfyUI nodes|

## 星数曲线

```mermaid
xychart-beta
    title "Fixed-Seed/Robin 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-07", "2026-12-18", "2026-12-22", "2026-12-23"]
    y-axis "stars" 15 --> 26
    line [16, 19, 20, 22, 23, 24, 25, 24, 25, 25]
```

2026-11-24 16 → 2026-12-23 25（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `26356ee263ce` · [字段定义](../../DATASET.md)*
