# Randy-H0/Grey-tts

⭐ 3 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/Randy-H0/Grey-tts) · [官网](https://thisvoiceisai.com) · 个人维护 · 中文 README

**开源多语言 TTS 与语音克隆模型，含 CLI、训练代码和离线 Windows 应用**

开源语音模型：提供 10 种语言的文本转语音、10-30 秒录音的语音克隆、语音转换与对话生成，基于 flow matching 与 KVAE-Audio 编解码器，44.1 kHz 输出。仓库包含模型权重、推理、训练与命令行工具，支持 LoRA 微调（约 3 GB 显存）；输出文件带 AI 标签与 AudioSeal 水印（EU AI Act art. 50）。终端用户可用离线 Windows 应用 Grey Studio（6 GB 起显卡可训练）或浏览器版。许可证仅限个人非商业用途，因部分训练数据为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 10 语言 TTS、语音克隆、语音转换、对话生成与录音内改词
- LoRA 微调与训练流水线（预处理/转写/编码/标注脚本）
- 离线 Windows 应用 Grey Studio，含节点编辑器与模型下载
- 输出带 AI 标签与 AudioSeal 水印

## 适用场景

- 为视频配音、播客或游戏角色生成多语言语音
- 用几分钟录音训练自己的克隆声音
- 在自己电脑上离线生成语音，数据不出本机
- 微调模型以新增语言或自有数据集

## 场景标签

`语音合成` `微调` · 领域:内容生成

## 证据(README 行号)

> L17: **Grey** is a free, open AI voice model: text to speech (TTS) in 10 languages, a clone of your voice from a short
> L22: *how* it talks: whispering, acting, fast, slow, timing and emphasis. It makes speech as continuous latents with flo
> L197: fine-tune of a few speakers (`lora_rank=16`, `grad_ckpt=True`) needs about 3 GB of GPU memory at a 3000-frame batc

## 星数曲线

```mermaid
xychart-beta
    title "Randy-H0/Grey-tts 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `c84e5a0c2161` · [字段定义](../../DATASET.md)*
