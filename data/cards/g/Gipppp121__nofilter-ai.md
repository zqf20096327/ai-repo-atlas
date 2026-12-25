# Gipppp121/nofilter-ai

⭐ 16 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/Gipppp121/nofilter-ai) · [官网](https://nofilter-ai.space.fast/) · 个人维护

**一条命令接入无审查开源模型：免费云端聊天或本地安装**

Python CLI 工具，提供两条使用路径：通过 AI Horde 众包网络免费云端聊天（无需账号与 API key，自动筛选无审查模型、按质量分排序并自动重试回退），或读取本机 GPU/RAM/磁盘后从 23 个模型的目录中挑选合适模型，自动安装 Ollama、拉取 Q4_K_M 文件并按可用内存设置 8K-64K 上下文。附带 20 题拒答测试与多模型对比命令，云端答案经拒答检测与自动重试处理。需要 Python 3.9+，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 免费云端聊天：接入 AI Horde 众包网络，无需账号与 API key
- 本地模式读取硬件后自动挑选模型并安装 Ollama，离线运行
- 20 题拒答测试与多模型并排对比命令
- 内置答案检查与自动重试/回退机制

## 适用场景

- 不想注册账号或购买 API key 就开始聊天
- 在本地硬件上离线运行指定尺寸的开源模型
- 对比多个模型对同一问题的回答情况
- 弱 GPU 或仅 CPU 的机器上运行小参数量模型

## 场景标签

`聊天机器人` `推理引擎` · 领域:对话与助手

## 证据(README 行号)

> L1: nofilter-ai: uncensored AI in one command. Free cloud right now, or your own GPU.
> L25: - **Local, offline.** It reads your GPU, RAM and free disk, picks the strongest model from a verified catalog of 23
> L69: nofilter chat            # chat now on the free cloud, no key

## 星数曲线

```mermaid
xychart-beta
    title "Gipppp121/nofilter-ai 星数(近 6 点)"
    x-axis ["2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-25"]
    y-axis "stars" 2 --> 17
    line [3, 9, 12, 15, 16, 16]
```

2026-12-17 3 → 2026-12-25 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `1121722772e8` · [字段定义](../../DATASET.md)*
