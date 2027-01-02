# gabotechs/MusicGPT

⭐ 1,480 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/gabotechs/MusicGPT) · 个人维护

**本地命令行文本生成/分析/分离音乐工具**

基于 audio.cpp 的命令行工具，无需 Python 或 PyTorch：从自然语言提示、歌词或参考音频生成 WAV 音乐（含实时流式模型）；musicgpt ask 对 wav 文件做音频问答与语音转录；musicgpt extract 按文字描述分离指定乐器或声音。内置 10 个 GGUF 模型可切换，后台守护进程保持模型常驻内存以加速重复运行。安装需 Rust 1.95+，首次运行自动下载运行时库与模型。部分 Ask 模型标注为非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/歌词/参考音频生成 WAV 音乐，支持流式输出
- 音频问答与转录（musicgpt ask）
- 按描述分离乐器或声音（musicgpt extract）
- 后台 daemon 保持模型热加载，内置 10 个可切换模型

## 适用场景

- 用提示词在本地生成 lofi 等风格的短音乐片段
- 分析一段歌曲的乐器、节奏、结构与情绪
- 从混音中提取鼓轨等指定音轨
- 让编码 agent 自动安装并调用音乐生成能力

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Generate, analyze, and separate music locally from the command line using `audio.cpp` — no Python, PyTorch, or manua
> L5: - **Text-to-music & remixing** — generate WAV audio from prompts, lyrics, or reference clips, with live stdout strea
> L61: Useful flags: `--model`, `--secs` (default `10`), `-o/--output` (`-` for stdout, `musicgpt-generated.wav` on a TTY)


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `c1f962f1ced6` · [字段定义](../../DATASET.md)*
