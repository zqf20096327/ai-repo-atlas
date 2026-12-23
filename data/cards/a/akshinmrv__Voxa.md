# akshinmrv/Voxa

⭐ 27 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/akshinmrv/Voxa) · [官网](https://voxa.servoogle.com) · 组织维护

**本地视频配音工具：翻译并保持台词与说话者同步**

本地运行的开源视频配音工具：用 Whisper 转录、翻译后以新语音合成并混入原视频音轨。核心机制是每条译文按原始台词起点对齐，配合限速、暂停利用与 LLM 精简改写避免漂移累积。提供 Windows 安装包（Voxa Studio 图形界面）、macOS/Linux 安装脚本、CLI 与 Docker 镜像。默认引擎免费，转录在本地执行；部分翻译/语音引擎需外部服务，商业化使用取决于所选引擎的各自条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐行按原始起点对齐的防漂移配音机制（四条放置规则）
- Whisper/faster-whisper 转录 + Google/OpenAI/Anthropic/OpenRouter/Ollama 翻译 + 7 种语音引擎（含 Chatterbox/VoxCPM2/XTTS 声音克隆）
- Voxa Studio 逐行编辑与局部重新合成，中断可续跑
- 支持 YouTube/Google Drive/S3 链接输入与内嵌字幕输出

## 适用场景

- 给视频配上目标语言配音且不希望台词逐渐错位
- 在本地离线完成转录与配音（Ollama + 本地语音引擎）
- 配音前人工校对译文再合成
- 为多说话人视频指定不同配音声线

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L16: Voxa transcribes a video with Whisper, translates what was said, speaks the translation in a
> L140: |Translation|Google|OpenAI, Anthropic, OpenRouter, Ollama (local)|

## 星数曲线

```mermaid
xychart-beta
    title "akshinmrv/Voxa 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-30", "2026-12-03", "2026-12-07", "2026-12-23"]
    y-axis "stars" 19 --> 28
    line [20, 22, 23, 24, 25, 26, 27, 27]
```

2026-11-24 20 → 2026-12-23 27（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `581caa43ce2c` · [字段定义](../../DATASET.md)*
