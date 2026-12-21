# strnad/HeartMuse

⭐ 29 · Python · MIT · 推送 2026-11-07 · [GitHub](https://github.com/strnad/HeartMuse) · [官网](https://github.com/strnad/HeartMuse) · 个人维护

**本地 AI 音乐生成器：歌词+音乐全程本地生成**

基于 Gradio 的本地 Web 界面，结合 HeartMuLa 音乐生成模型（RL/Base 两个变体，最长 240 秒）与本地 LLM（Ollama）或 OpenAI API 的歌词、标题、标签生成。支持逐字段独立控制 AI 参与范围、引号锁定歌词保护、自然语言编辑指令、参考音频风格迁移（MuQ-MuLan）、基于 Whisper 的歌词转录（HeartTranscriptor）、1-10 批量变体与种子复现。生成结果以 MP3+JSON 存于 output/ 目录。安装脚本自动建虚拟环境并克隆 HeartMuLa 库；需 NVIDIA GPU（16GB+ VRAM 推荐，12GB 可能可用，另有较慢的 CPU 回退）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HeartMuLa 本地音乐生成（最长 240s），优化解码约 5x 实时（RTX 3090 Ti）
- 逐字段 AI 生成控制，引号歌词 100% 锁定保护
- Ollama 本地 LLM 与 OpenAI API 一键切换
- 风格迁移、歌词转录、批量变体与种子复现

## 适用场景

- 完全本地离线生成带歌词的完整歌曲
- 用自己的歌词让 AI 补全标题、标签等元数据
- 上传参考音频影响生成曲风
- 从现有音频中提取歌词再做二次创作

## 场景标签

`语音识别` `AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: **HeartMuse** is an intuitive web-based interface for creating high-quality AI-generated music **completely locally*
> L29: - **HeartMuLa Music Generation** - two model variants (RL and Base), up to 240s songs
> L38: - **100% Local** - everything runs on your machine with Ollama (or use OpenAI API)

## 星数曲线

```mermaid
xychart-beta
    title "strnad/HeartMuse 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-11-22 29 → 2026-12-21 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `d8013f6b1a61` · [字段定义](../../DATASET.md)*
