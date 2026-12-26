# ratneshjha/Clapboard

⭐ 80 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ratneshjha/Clapboard) · 个人维护

**把故事转成分镜、剧照与 AI 视频片段的本地应用**

基于 Flask 的本地 Web 应用：读取故事后由 LLM writer 拆分场景节拍、撰写对话（默认印地语，约 10 秒/段）、规划机位与服装，再用 Qwen-Image/P-H3/Ideogram 生成剧照、用 ComfyUI 或 fal.ai 的 MiniMax H3 工作流生成视频片段并合成为成片。提供角色/场景参考图保持一致性、草稿预览与花费上限控制。可选本机 ComfyUI 路径或云端路径，本机路径需要显存充足的显卡；输出含 .srt 字幕与供 DaVinci Resolve 使用的 EDL。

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

- 故事→节拍→对话→剧照→视频片段→成片的完整流水线
- Writer 支持 Ollama（离线）、Gemini 或 NVIDIA/OpenAI 兼容 API
- 剧照生成支持 Qwen-Image 2.1、P-H3 与 Ideogram（JSON prompt）
- 导出剪辑包（片段、EDL、shot list）供 DaVinci Resolve 使用

## 适用场景

- 在本地 PC 上把小说/story 文本转成可剪辑的 AI 视频短片
- 无强显卡时用云端 API（fal.ai/Ideogram）生成片段与剧照
- 为角色设定参考图与服装方案，保持跨场景一致性
- 生成分镜与字幕后导入 DaVinci Resolve 做后期剪辑

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L5: Your story -> beats -> dialogue -> stills -> MiniMax H3 clips (ComfyUI or fal.ai) -> one finished film.
> L21: Clapboard itself is a small app that runs on your computer and opens in your browser. The writer can be Ollama (off

## 星数曲线

```mermaid
xychart-beta
    title "ratneshjha/Clapboard 星数(近 5 点)"
    x-axis ["2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 72 --> 81
    line [73, 77, 78, 79, 80]
```

2026-12-21 73 → 2026-12-26 80（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `c1cd5c9e27f0` · [字段定义](../../DATASET.md)*
