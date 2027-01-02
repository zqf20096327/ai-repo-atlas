# masis-ai/masis-dub

⭐ 49 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/masis-ai/masis-dub) · [官网](https://masis.ai) · 组织维护

**本地视频 AI 配音工具：翻译视频到 600+ 语言并保留原声**

在本地机器上对视频进行配音翻译的命令行工具，流程包括：Mel-Band RoFormer 分离对白与背景音、faster-whisper 本地转录、说话人识别（脚本或 ECAPA 声纹聚类）、翻译（Claude/OpenAI API 或本地 OpenAI 兼容服务器）、零样本声音克隆重配音、混音输出。每步产物保存于工作目录，可编辑翻译后仅重跑变更步骤。带本地 Web 界面。默认语音模型许可为 CC BY-NC 非商业用途，qwen3 模型可商业使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 600+ 语言翻译配音，保留原始说话人声音（零样本声音克隆）
- 分离对白与背景音，配音轨与原声轨双轨输出
- 翻译支持 Claude/OpenAI API 或 Ollama 等本地 OpenAI 兼容服务器
- 每步产物落盘，可编辑翻译 JSON 后增量重跑

## 适用场景

- 把剧集或视频配音翻译成其他语言且保持原角色的声音
- 完全离线处理视频，内容不出本机
- 编辑中间翻译文件后重跑生成调整后的配音

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L9: Dub a video into another language, in the original actors' voices, on your own machine.
> L19: 1. **Separates** the soundtrack into dialogue and background (music + effects) with Mel-Band RoFormer models.
> L21: 2. **Transcribes** every word with its time (faster-whisper large-v3).

## 星数曲线

```mermaid
xychart-beta
    title "masis-ai/masis-dub 星数(近 11 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 5 --> 53
    line [9, 20, 24, 31, 42, 43, 45, 46, 48, 49, 49]
```

2026-12-14 9 → 2027-01-02 49（+40）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a2c38668906d` · [字段定义](../../DATASET.md)*
