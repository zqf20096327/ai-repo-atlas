# Gipppp121/nofilter-ai

⭐ 16 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Gipppp121/nofilter-ai) · [官网](https://nofilter-ai.space.fast/) · 个人维护

**一条命令接入无审查 AI 聊天：免费云端或本地 GPU 模型**

提供两条聊天路径的命令行工具：免费云路径接 AI Horde 众包网络，过滤出无审查模型并自动择优、重试与回退，无需账号或 API key；本地路径读取 GPU/RAM/磁盘，从 23 个模型目录中选出适配者，安装 Ollama 并从 Hugging Face 拉取 Q4_K_M 文件、按内存设置 8K–64K 上下文。附带 20 题拒答测试、多模型对比、五个专家 agent、本地 OpenAI 兼容 API 与浏览器聊天界面。需 Python 3.9+，无第三方依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费云路径通过 AI Horde 使用无审查开源模型，零 API key
- 本地路径自动检测 GPU/RAM/磁盘并安装调优的 Ollama 模型
- nofilter test 计测 20 个常见拒答问题的真实回答数
- nofilter serve 提供本地 OpenAI 兼容 API（含 SSE 流式）

## 适用场景

- 不想注册账号或付费 API，直接开始聊天
- 根据自己的 GPU 显存自动挑选并安装合适的本地模型
- 用无审查模型测试主流助手的拒答行为
- 为本地开发工具接入零 key 的 OpenAI 兼容端点

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L1: nofilter-ai: uncensored AI in one command. Free cloud right now, or your own GPU.
> L26: - **Free cloud, right now.** It talks to AI Horde, a crowdsourced network where volunteers serve open models. nofil
> L27: - **Local, offline.** It reads your GPU, RAM and free disk, picks the strongest model from a verified catalog of 23

## 星数曲线

```mermaid
xychart-beta
    title "Gipppp121/nofilter-ai 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-29"]
    y-axis "stars" 2 --> 17
    line [3, 9, 12, 15, 16, 16]
```

2026-12-17 3 → 2026-12-29 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c4097c209113` · [字段定义](../../DATASET.md)*
