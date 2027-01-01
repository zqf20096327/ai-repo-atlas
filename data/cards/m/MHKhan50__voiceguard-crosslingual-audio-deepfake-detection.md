# MHKhan50/voiceguard-crosslingual-audio-deepfake-detection

⭐ 10 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/MHKhan50/voiceguard-crosslingual-audio-deepfake-detection) · 个人维护

**面向研究者的跨语言语音深伪检测基准与校准实验**

研究原型项目，在电话线路退化（窄带模拟、噪声、Opus 编码）与未见生成器条件下评测 AI 生成语音检测。基于冻结 WavLM Base+ 隐藏层特征（第 3/6/9/12 层）配合逻辑回归与 MLP 分类器，用 ASVspoof 2019 LA 数据做基线实验，在 In-the-Wild 上做域外测试，输出 EER、Cllr、ECE、abstention 等指标并提供两参数 LLR 重校准流程。附浏览器 demo（Hugging Face Space，ONNX 模型、本地推理）与 Kaggle notebook 运行路径。README 明确声明这是研究原型而非经过验证的取证检测器，校准在清洁数据上拟合、不能迁移到噪声线路。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 冻结 WavLM Base+ 多层特征 + MLP/逻辑回归分类器与 LLR 校准
- 四类信道条件评测：清洁、模拟电话线、15 dB 噪声、Opus 16 kbps
- 浏览器 demo 上传或录音本地推理（音频不离开设备），ONNX 模型另发布于 Hugging Face 与 Kaggle Models
- EER/Cllr/ECE/abstention 覆盖度误差等多指标与三种子复现结果

## 适用场景

- 在电话信道退化条件下复现语音深伪检测基线实验
- 测试检测器对未见语音生成器与跨语言数据的泛化
- 研究校准与弃答策略对高置信错误的影响
- 用浏览器 demo 快速对短音频片段打分

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Working title:** Beyond Clean Audio: Calibrated Cross-Lingual Detection of AI-Generated Speech under Telephony Deg
> L25: A browser demo (below) takes a short audio clip and returns a three-way verdict (likely real / uncertain / likely
> L71: line with 15 dB noise, Opus at 16 kbps) and normalised. Hidden states 3, 6, 9 and 12 of frozen WavLM Base+ are

## 星数曲线

```mermaid
xychart-beta
    title "MHKhan50/voiceguard-crosslingual-audio-deepfake-detection 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `428dddee1c09` · [字段定义](../../DATASET.md)*
