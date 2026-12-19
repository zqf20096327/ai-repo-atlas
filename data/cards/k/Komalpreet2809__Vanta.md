# Komalpreet2809/Vanta

⭐ 10 · Python · 推送 2026-09-05 · [GitHub](https://github.com/Komalpreet2809/Vanta) · [官网](https://vanta.komalpreet.me/) · 个人维护

**从嘈杂录音中按参考片段提取目标说话人语音**

给定约5秒目标说话人参考片段和最长30秒的混合录音，输出仅含该说话人的音轨及去除内容的残差音轨。分离器采用 Conv-TasNet 结构（3.5M 参数），说话人编码器采用 ECAPA-TDNN（6.0M 参数），两者均在本仓库从零训练，指纹以加性偏置注入全部24个分离块。训练数据为 LibriSpeech、AMI、WHAM!、MUSAN、RIRS_NOISES 合成的混合音频；未见说话人测试集上 SI-SDR 中位数 +9.28 dB。后端为 FastAPI，前端 Next.js，部署到 Hugging Face Space 与 Vercel，CPU 推理约 0.2× 实时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 分离器与说话人编码器均从零训练，无预训练权重参与生产
- 说话人指纹注入全部24个 TCN 块做逐层条件化
- extracted + residue 可精确重构输入混合
- /health 接口报告当前激活的后端与检查点

## 适用场景

- 会议或多人重叠录音中提取指定说话人的语音
- 为说话人验证流程准备干净的参考音轨
- 在消费级 8 GB GPU 上复现完整训练流程

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: Give Vanta a short reference clip of someone's voice and a messy recording.
> L6: It returns only that person — plus a residue track of everything it removed.
> L18: **`+9.28 dB`** median SI-SDR on unseen speakers &nbsp;·&nbsp; **`9.5M`** parameters &nbsp;·&nbsp; **`0`** pretraine

## 星数曲线

```mermaid
xychart-beta
    title "Komalpreet2809/Vanta 星数(近 2 点)"
    x-axis ["2026-12-17", "2026-12-19"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-17 10 → 2026-12-19 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e130b8650c49` · [字段定义](../../DATASET.md)*
