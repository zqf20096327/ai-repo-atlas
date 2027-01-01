# Open-Less/openless

⭐ 4,380 · Rust · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Open-Less/openless) · [官网](https://openless.top) · 个人维护 · 中文 README

**六大平台开源 AI 语音输入工具：按住说话松开即得润色文本**

跨平台语音输入应用，覆盖 macOS、Windows、Linux、Android、iOS 与 HarmonyOS。按住快捷键说话、松开后在光标处插入经 LLM 后处理的文本或结构化提示词。采用 ASR + LLM 两阶段或单步多模态两种管线，支持约 30 个语音引擎与 20+ 个 LLM 的自由组合，也支持本地离线模型。内置风格包与应用感知自动切换、个人词典与纠错规则、最长 1 小时连续录音、手机局域网远程输入与端到端加密同步。应用本体免费开源，用户自配 API key 或本地模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- ASR+LLM 两阶段管线：~30 个语音引擎与 20+ LLM 可混搭，含本地离线引擎
- 风格包与应用感知自动切换：按应用类别或具体应用自动选择润色风格
- 10–20 段连续听写后台排队，支持最长 1 小时录音
- 个人词典、纠错规则与可选光标上下文消歧

## 适用场景

- 对着 AI 编程助手口述长需求，自动整理成结构化提示词
- 在任何应用的光标处语音输入并自动去除口水词与口头修正
- 用母语口述、输出英文邮件或 PR 文本
- 手机浏览器远程向电脑光标处听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Hold a hotkey and talk. Turn complete spoken thoughts into clean, structured text or ready-to-run AI prompts straig
> L137:  - **Two-Stage (ASR + LLM)**: Mix Volcengine (Doubao ASR), Alibaba Bailian, iFlytek RTASR, Tencent Hunyuan, Google
> L44: OpenLess is a cross-platform, open-source AI voice-input app covering **macOS, Windows, Linux, Android, iOS, and Ha

## 星数曲线

```mermaid
xychart-beta
    title "Open-Less/openless 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 4199 --> 4396
    line [4215, 4225, 4230, 4233, 4241, 4247, 4256, 4265, 4267, 4279, 4289, 4293, 4301, 4309, 4318, 4320, 4328, 4335, 4336, 4342, 4351, 4360, 4362, 4366, 4375, 4379, 4380]
```

2026-12-03 4,215 → 2027-01-01 4,380（+165）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e2e7830fd984` · [字段定义](../../DATASET.md)*
