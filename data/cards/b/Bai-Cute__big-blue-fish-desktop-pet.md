# Bai-Cute/big-blue-fish-desktop-pet

⭐ 423 · C# · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Bai-Cute/big-blue-fish-desktop-pet) · 个人维护 · 中文 README

**内置 4B 本地模型的 Windows/Linux/macOS AI 鲸鱼娘桌宠**

住在桌面上的 AI 陪伴软件，形象为 DeepSeek 二创鲸鱼娘。读取前台窗口画面并经 OCR（Windows OCR/Tesseract/Apple Vision）整理后交给内置 Qwen3.5-4B GGUF 模型（llama.cpp 本地推理，Vulkan/Metal，可 GPU 或 CPU），以文字气泡输出陪伴话语；无对话历史与记忆，读屏内容不上传云端。内置 106 段动画，含天气播报、IT之家科技新闻、节日/季节动作。标准版可经 ACP 连接 21 款 CLI Agent 实现长对话与电脑操控；另有编译期移除 Agent 连接的无ACP版。离电时自动暂停 AI 推理以节省续航。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 Qwen3.5-4B Q4_K_M GGUF 模型，llama.cpp 本地推理，支持 Vulkan/Metal GPU 加速与自动回退 CPU
- OCR 读取前台窗口画面后生成陪伴话语，读屏仅本机处理
- 经 ACP（Agent Client Protocol）一键连接 21 款 CLI Agent（Claude Code、Codex CLI、Gemini CLI 等）
- 106 段动画与节日、季节、三餐联动；离电自动暂停推理

## 适用场景

- 桌面上想要一个会说关心话语的本地模型桌宠
- 离线/隐私场景下读屏生成陪伴内容
- 通过已安装的 CLI Agent 与桌宠长时间对话或操控电脑

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L17: 蓝色大肥鱼是一款住在电脑桌面上的 AI 桌宠软件，支持 Windows、Linux 与 macOS。她是一位蓝发的小鲸鱼娘，形象来自对 DeepSeek 的二创虚拟形象“蓝色大肥鱼”。软件内置 4B 本地大模型，借助 OCR 技术
> L94: 鱼鱼使用 Qwen3.5-4B 的 Q4_K_M 量化 GGUF 模型，由随包分发的 llama.cpp（b10809，Windows／Linux 使用 Vulkan，macOS 使用 Metal）在本机推理，可以使用 GPU 加
> L102: 从 1.1.0 起，标准版的蓝色大肥鱼通过 ACP（Agent Client Protocol）连接主人电脑上已经安装的 CLI Agent。连接只需在设置里点选一次：鱼鱼会在后台启动所选的 Agent，为自己开一个专用对话，并

## 星数曲线

```mermaid
xychart-beta
    title "Bai-Cute/big-blue-fish-desktop-pet 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-07"]
    y-axis "stars" 41 --> 457
    line [75, 283, 300, 314, 317, 325, 333, 349, 359, 370, 373, 378, 382, 384, 388, 394, 398, 402, 404, 408, 412, 418, 421, 423, 423]
```

2026-11-07 75 → 2026-12-07 423（+348）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e1d14f8302b4` · [字段定义](../../DATASET.md)*
