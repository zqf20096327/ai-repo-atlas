# sophiie-ai/whispur

⭐ 14 · Swift · MIT · 推送 2026-12-28 · [GitHub](https://github.com/sophiie-ai/whispur) · [官网](https://whispur.app) · 组织维护

**macOS 菜单栏语音听写工具：按住快捷键说话，粘贴成文本**

驻留在 macOS 菜单栏的听写应用：按住（或切换）快捷键录音，本地或云端引擎转写，可选 LLM 清理文稿后粘贴回当前光标处，并保留剪贴板内容。默认本地优先：无云端 key 时在 Apple silicon 上用 NVIDIA Parakeet（Intel 用 Apple 设备端识别）转写，无需任何 API key。支持自定义词汇表与清理提示词、填充词与口述符号的免 AI 文本修正、Activity 日志重试与失败录音保留、私有评测用例跑清理提示词评分。提供签名 DMG 下载，也可源码构建；Homebrew 安装计划中尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地优先：无云端 key 时默认设备端转写（Parakeet / Apple），无需 API key
- 多供应商 STT 矩阵：Apple、Parakeet、OpenAI、Groq、Deepgram、ElevenLabs、Mistral、Meta Muse
- 可选 LLM 文稿清理，可一键关闭；Use raw 快捷键可撤回清理结果
- 自定义词汇表（含"听错为"提示）与单条可编辑清理提示词，附清理评分脚本

## 适用场景

- 在任意 macOS 应用里用语音替代键盘输入文字
- 断网或不愿数据出本机的环境下做本地语音转写
- 技术听写场景自定义术语表并校准清理提示词

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Whispur is a macOS menu-bar dictation app that turns speech into polished text and drops it straight back into the a
> L30: - Local-first by default: with no cloud speech key, Whispur uses NVIDIA Parakeet on Apple silicon (Apple on-device 

## 星数曲线

```mermaid
xychart-beta
    title "sophiie-ai/whispur 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 9 --> 15
    line [10, 11, 12, 14, 14]
```

2026-12-02 10 → 2026-12-31 14（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `8c5040c0314e` · [字段定义](../../DATASET.md)*
