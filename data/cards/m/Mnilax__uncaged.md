# Mnilax/uncaged

⭐ 11 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/Mnilax/uncaged) · 个人维护

**给本地用户按硬件挑选并安装无审查模型，带私有浏览器聊天**

一个 Python CLI 工具：读取本机 GPU/VRAM/RAM 与磁盘，对约 2,000 个无审查开源模型按 UGI 自由度、NatInt 智力与 Hugging Face 下载量排序，结合 GGUF 头部 KV cache 估算显存占用，通过 Ollama 安装最合适的量化模型，并启动仅监听本机的浏览器聊天界面（127.0.0.1:8765），支持对比模式、图片输入、思考过程显示与导出。每周一刷新目录，MIT 许可，Windows/macOS/Linux 可用，Python 3.9+ 无第三方依赖，无需账号或 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 UGI/NatInt/HF 下载量对约 2,000 个无审查模型排序，每周刷新目录
- 读取 GPU/VRAM/RAM 后按 8 条赛道（综合、智力、写作、推理、视觉、速度、热门、未评分）给出适配推荐
- 通过 Ollama 自动选择量化与上下文长度，并在安装后实测速度
- 私有浏览器聊天（127.0.0.1:8765）支持 A/B 对比与图片输入

## 适用场景

- 在本机一键安装并运行无审查本地模型聊天
- 根据自己显卡/内存找到能跑的模型与量化版本
- 对比无审查版与原版模型对同一问题的回答差异
- iPhone/Android 上按 RAM 选择 PocketPal AI 可用的模型文件

## 场景标签

`聊天机器人` `模型评测` · 领域:对话与助手

## 证据(README 行号)

> L4:  uncaged reads your hardware, ranks about 2,000 uncensored open models by how freely they answer, how much they know
> L84:  1. uncaged reads your GPU, the VRAM already in use, RAM and free disk. 2. It ranks about 2,000 uncensored models b
> L180: A private chat at `http://127.0.0.1:8765`, served from your machine and talking only to your local Ollama.

## 星数曲线

```mermaid
xychart-beta
    title "Mnilax/uncaged 星数(近 7 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 12
    line [3, 5, 6, 9, 10, 11, 11]
```

2026-12-13 3 → 2027-01-01 11（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c98686e514e4` · [字段定义](../../DATASET.md)*
