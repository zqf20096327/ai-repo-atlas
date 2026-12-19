# masis-ai/masis-dub

⭐ 43 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/masis-ai/masis-dub) · [官网](https://masis.ai) · 组织维护

**本地运行的 AI 视频配音工具：翻译为 600+ 种语言并保留原声**

命令行与本地 Web 界面形式的视频自动配音工具，本地执行六步流水线：用 Mel-Band RoFormer 分离人声与背景音、faster-whisper 转写、ECAPA 声纹聚类或剧本识别说话人、翻译、零样本声音克隆重新配音、混音输出视频。翻译可接 Claude/OpenAI API、Claude Code CLI 或本地 OpenAI 兼容服务器（Ollama 等）。macOS/Linux 脚本安装，Windows 有安装包，也可 pip 安装。默认语音模型权重为 CC BY-NC 非商业许可。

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

- 六步流水线：分离、转写、说话人识别、翻译、声音克隆、混音
- 翻译支持 Claude/OpenAI API 或本地模型（Ollama/LM Studio/llama.cpp/vLLM），转写始终本地运行
- 支持两种可切换语音模型及自定义模型接口
- 每步结果落盘为中间文件，可编辑翻译后增量重跑

## 适用场景

- 把剧集或视频配音成其他语言并保留原说话人音色
- 离线环境下用本地模型翻译，数据不出本机
- 对自动翻译结果手动编辑后重新生成配音

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L8: Dub a video into another language, in the original actors' voices, on your own machine.
> L23: 4. **Translates** every line with Claude, OpenAI or a local model (Ollama, LM Studio), sized to fit the time the or
> L28: 6. **Mixes** the new voices over the clean background and writes a video. The dub is the first audio track and the

## 星数曲线

```mermaid
xychart-beta
    title "masis-ai/masis-dub 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 6 --> 46
    line [9, 20, 24, 31, 42, 43]
```

2026-12-14 9 → 2026-12-19 43（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `c8acddfd71d2` · [字段定义](../../DATASET.md)*
