# landpai/cwick

⭐ 275 · C · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/landpai/cwick) · [官网](https://www.landpai.cn/?lang=en) · 个人维护

**在单台 Apple Silicon Mac 上完整运行未裁剪大模型的纯 C 推理引擎**

用 C11 写成的端侧推理引擎，以单一二进制、无第三方依赖、无 Python 的形式读取官方发布的 checkpoint 并通过 OpenAI 兼容 API 提供服务；支持十五个 checkpoint，覆盖文本、图像、视频、音乐与语音管线，每次仅驻留一个模型，通过 /v1/models/switch 热切换。设计点为 128 GiB 内存的 Apple Silicon 机器：权重库放在 SSD 上按需流式读取，专家量化但 top-k 与层结构不裁剪。项目本身是「由 AI agent 从零编写并自我迭代」的实验产物，引擎即该循环的输出。仅支持 Apple Silicon 与 Metal，不支持 NVIDIA/ROCm。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 单一 C 二进制、无第三方依赖、无转换步骤，直接读取发布的 checkpoint
- 十五个 checkpoint 端到端支持，覆盖文本/多模态/图像/视频/音乐/语音
- SSD 流式读取专家权重，128 GiB 内存机器运行 18–475 GiB 模型
- OpenAI 兼容 chat API 与概率决策读取两种输出方式

## 适用场景

- 在 128 GiB Apple Silicon Mac 上本地完整运行 MoE 大模型
- 通过 OpenAI 兼容 API 在本地提供文本/图像/音乐/语音生成
- 研究 SSD 流式加载与专家权重调度的实现方式

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L9: checkpoint as published and serves it through an OpenAI-compatible API.
> L21: Fifteen checkpoints are supported end to end today — not by design a closed list,
> L122: * **Apple Silicon**, with 128 GiB as the design point. The planner reads the
> L164: - **One binary, four subcommands**: `setup` (synthetic verification model), `run`

## 星数曲线

```mermaid
xychart-beta
    title "landpai/cwick 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-26"]
    y-axis "stars" 260 --> 276
    line [261, 267, 268, 271, 275, 275]
```

2026-12-14 261 → 2026-12-26 275（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `4fe6cb877239` · [字段定义](../../DATASET.md)*
