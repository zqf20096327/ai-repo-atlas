# Ashelycole1/RUSTCUT

⭐ 3 · Rust · Apache-2.0 · 推送 2026-12-28 · [GitHub](https://github.com/Ashelycole1/RUSTCUT) · [官网](https://rustcut-site.vercel.app) · 个人维护

**Rust 编写的视频编辑器，通过自然语言让 AI 完成剪辑**

RustCut 是一个桌面视频编辑器，内置 AI 导演（Director）：读取片段与音乐后进行节拍切分、添加字幕与标题、调色、混音，并在真实时间线上展示结果，每一步可撤销。AI 部分原生运行在 Claude 上，也兼容 OpenAI 风格 Chat Completions API 的多家服务及本地 Ollama/LM Studio；通过 MCP 暴露 92 个工具，支持让 Claude Code 等外部 agent 直接操作剪辑。渲染依赖 FFmpeg，密钥可选，无密钥时可手动剪辑。目前仅支持本地运行，无移动端或在线版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 MCP 提供 92 个工具，供外部 AI agent 编辑视频
- 支持多家模型服务商与本地 Ollama/LM Studio，密钥仅存本机
- 时间线编辑可逐步撤销，AI 与人工操作共用同一撤销机制
- 自带演示命令 rustcut demo，无需账号与密钥即可生成示例视频

## 适用场景

- 输入自然语言指令让 AI 按音乐节拍剪辑片段并加字幕
- 让 Claude Code 等 agent 通过 MCP 批量产出竖版短视频
- 去除口播视频中的静音与填充词后自动加字幕

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L5: RustCut is a video editor written in Rust, with an AI director inside. It plans the shots, cuts to the beat,
> L69: 2. **Wake up the Director.** Press the gear, pick your AI provider and paste your key. It stays on your computer. N
> L154: RustCut speaks MCP, so any AI agent that does can edit video with it: **Claude Code, Codex, Gemini CLI, Antigravit

## 星数曲线

```mermaid
xychart-beta
    title "Ashelycole1/RUSTCUT 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `1a532acbb3c5` · [字段定义](../../DATASET.md)*
