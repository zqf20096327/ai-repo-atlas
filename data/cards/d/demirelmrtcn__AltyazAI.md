# demirelmrtcn/AltyazAI

⭐ 4 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/demirelmrtcn/AltyazAI) · 个人维护

**给英文视频生成土耳其语字幕的本地桌面应用**

桌面工具（PySide6 图形界面 + 命令行）：拖入文件或粘贴链接（含播放列表/频道），用 Whisper 转录、Ollama 或 Claude API 翻译，输出带可切换土耳其语字幕轨与章节的 .mkv，原视频音视频不重新编码。还提供章节摘要、批量队列、断点续跑、实时字幕模式（监听系统声音）。界面为土耳其语；源码运行需 Python 3.11+、uv 和 Ollama；Windows 提供免安装单文件 exe。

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

- Whisper 转录 + Ollama/Claude 翻译，默认全流程本地运行
- 输出单一 .mkv，含可开关的土耳其语字幕轨与写入文件的章节
- 支持播放列表/频道批量处理、任务中断后续跑
- 实时模式监听系统声音并悬浮显示译文

## 适用场景

- 给英语课程视频生成土耳其语字幕并保留英文术语
- 批量处理 YouTube 播放列表并生成章节摘要
- 观看外文直播/视频时实时查看土耳其语字幕

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: Drop in a file or paste a link and get the same video back with a Turkish subtitle track. It runs on your own comput
> L96:   A["Link or file"] --> B["Whisper<br/>speech to text"]
> L103: With Ollama, both transcription and translation run on your machine. The Claude API is optional; if you choose it,

## 星数曲线

```mermaid
xychart-beta
    title "demirelmrtcn/AltyazAI 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-23"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-20 4 → 2026-12-23 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1f57d7599a79` · [字段定义](../../DATASET.md)*
