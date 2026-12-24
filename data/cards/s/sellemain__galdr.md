# sellemain/galdr

⭐ 11 · Python · MIT · 推送 2026-10-22 · [GitHub](https://github.com/sellemain/galdr) · [官网](https://sellemain.com/listen) · 个人维护

**面向 AI agent 的确定性音乐感知分析库**

galdr 将音频信号转化为时序化的、可检视的监听状态轨迹：提取注意力、压力、和声、旋律、泛音、静音/再入等信号衍生特征（默认半秒步长），组装为可交付给 LLM 的 ARC 提示包，支持 Claude、OpenClaw 等运行时。输出确定性可比较。提供 CLI 与 Python 库；音频-capable 模型可额外提交 Inner Ear 见证包（Gemini/OpenRouter 适配器）。0.8.0 仅接受本地文件，旋律跟踪单声部、色度基于 12-bin 西方参考。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 半秒步长的时序监听状态流（attention/pressure/harmony/melody 等）
- ARC 提示包系列（8 种阅读透镜）组装音频证据供 agent 解读
- vocal_timing.v1 时间戳包仅接受时间与出处、拒绝歌词文本字段
- 发布 PyPI 包、源码安装与 ghcr 容器三种运行方式

## 适用场景

- 让编码/聊天 agent 读取音频分析轨迹并撰写有依据的听感文字
- 批量分析本地音频文件生成结构与模式断点证据
- 为音频-capable 模型准备限时/可溯源的感官证据包

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L5: galdr analyzes audio into time-ordered, signal-derived proxies for attention, pattern, heard-pressure motion, surfac
> L7: galdr runs signal analysis first. It samples timed features (the perception stream uses half-second hops by default)
> L27: - **Prompt packets for AI agents:** assembled evidence for Claude, `llm`, OpenClaw, or another runtime.

## 星数曲线

```mermaid
xychart-beta
    title "sellemain/galdr 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-16 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `2f983ca30353` · [字段定义](../../DATASET.md)*
