# Open-Less/openless

⭐ 4,351 · Rust · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Open-Less/openless) · [官网](https://openless.top) · 组织维护 · 中文 README

**开源跨平台语音输入工具：按住说话，松开得结构化文字**

用 Rust/Tauri 构建的 AI 语音输入应用，覆盖 macOS、Windows、Linux、Android、iOS 与 HarmonyOS 六平台。用户按住快捷键说话，松开后经两阶段流程（ASR 转录 + LLM 润色）在光标处输出清洗后的结构化文本或可直接使用的 AI 提示词。可混搭约 30 种语音引擎与 20+ LLM（云端或本地离线），提供风格包市场、按应用自动切换风格、个人词典与纠错规则、连续听写（10-20 段排队、最长 1 小时录音）、手机远程输入、端到端加密同步等。桌面端通过 GitHub Releases 安装包或 Homebrew cask 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按住快捷键说话，松开后 ASR+LLM 两阶段处理，在光标处输出润色/结构化文本
- 可混配约 30 种语音引擎（火山引擎、阿里百炼、iFlytek、本地 sherpa/MLX 等）与 20+ LLM
- 风格包与风格市场，支持按应用/应用类别自动切换风格
- 连续听写排队、最长 1 小时录音、手机 LAN 远程输入与加密同步

## 适用场景

- 向 AI 编程助手口述功能需求，生成结构化长提示词
- 在邮件、PR、文档中语音输入并实时翻译成英文
- 免打字的长会议记录或长篇口述整理
- 配置本地离线模型做不联网的语音听写

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7:  Hold a hotkey and talk. Turn complete spoken thoughts into clean, structured text or ready-to-run AI prompts straig
> L42: OpenLess is a cross-platform, open-source AI voice-input app covering **macOS, Windows, Linux, Android, iOS, and Ha
> L135:  - **Two-Stage (ASR + LLM)**: Mix Volcengine (Doubao ASR), Alibaba Bailian, iFlytek RTASR, Tencent Hunyuan, Google

## 星数曲线

```mermaid
xychart-beta
    title "Open-Less/openless 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 4151 --> 4369
    line [4169, 4176, 4180, 4188, 4194, 4206, 4215, 4225, 4230, 4233, 4241, 4247, 4256, 4265, 4267, 4279, 4289, 4293, 4301, 4309, 4318, 4320, 4328, 4335, 4336, 4342, 4351]
```

2026-11-26 4,169 → 2026-12-25 4,351（+182）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `1ca6c65ea884` · [字段定义](../../DATASET.md)*
