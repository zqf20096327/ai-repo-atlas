# kylezhu88/TriDrake

⭐ 12 · C++ · MIT · 推送 2026-12-31 · [GitHub](https://github.com/kylezhu88/TriDrake) · [官网](https://x.com/KylezResearch) · 个人维护

**骁龙 X2 笔记本上 NPU+GPU+CPU 协同运行 Qwen 35B 本地模型**

面向 Windows 11 ARM64 的本地推理引擎，当前针对一个模型（Qwen4-35B-A3B）与骁龙 X2 Elite 芯片家族优化：在一份权重与对话上同时调用 NPU、GPU、CPU 三个计算单元，并用 draft model 加速生成。以预编译 ZIP 发布，解压即用、无需安装；启动后提供浏览器聊天页、OpenAI 兼容 API（供 VS Code、Codex 等编码工具接入）和 Anthropic API（供 Claude Code 使用）。限制：仅支持该模型与该芯片家族，32 GB 内存笔记本不可用，单回答串行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- NPU/GPU/CPU 三单元协同读写同一份权重
- draft model 加速生成，默认模式平均 78 tokens/s
- 最长 512K 上下文，支持文本与图片输入
- 同时提供 OpenAI 与 Anthropic 兼容 API 端点

## 适用场景

- 在骁龙 X2 Elite 笔记本上离线运行 35B 本地模型
- 给本机或局域网内的编码工具（如 Claude Code）提供本地推理后端
- 读取与长文本分析（支持到 50 万 tokens 上下文）

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: An inference engine currently optimized for one model on one family of chips: **Qwen4-35B-A3B on the Snapdragon X2 E
> L94: |**OpenAI API,** for chat programs and coding tools|`http://127.0.0.1:8484/v1`|

## 星数曲线

```mermaid
xychart-beta
    title "kylezhu88/TriDrake 星数(近 4 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 13
    line [3, 10, 12, 12]
```

2026-12-30 3 → 2027-01-02 12（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `a2d4a4a3d9fe` · [字段定义](../../DATASET.md)*
