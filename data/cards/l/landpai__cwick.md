# landpai/cwick

⭐ 275 · C · MIT · 推送 2026-12-20 · [GitHub](https://github.com/landpai/cwick) · [官网](https://www.landpai.cn/?lang=en) · 个人维护

**单台 Apple Silicon Mac 上完整运行 12 个原版大模型检查点的纯 C 推理引擎**

以单个 C 二进制形式提供的本地推理引擎，无需第三方依赖与 Python，不转换检查点，直接读取原始权重分片并通过 OpenAI 兼容 API 提供文本/多模态、文生图、文生视频、音乐与语音服务。质量约束为不剪枝、不减 top-k、不降精度，权重主体驻留 SSD，按 token 流经总线。同一时刻仅驻留一个模型，通过 /v1/models/switch 热切换。仅支持 Apple Silicon（128 GiB 为设计点），不支持 NVIDIA/ROCm。项目由 AI agent 在优化-编译-部署-反馈闭环中从零写成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 12 个检查点端到端运行：7 个文本/多模态 + 图像、视频、2 个音乐与语音管线
- 无剪枝/无量化降级的完整检查点运行，缺失分片时快速失败
- 通过 OpenAI 兼容 API、/v1/videos 任务接口与 WebSocket 语音双工提供服务
- 内置 web 控制台与 /v1/metrics，四种子命令 setup/run/serve/doctor

## 适用场景

- 在 Apple Silicon Mac 上以 API 形式运行 GLM、DeepSeek、Qwen 等原版权重
- 在本地调用文生图、文生视频与音乐生成管线
- 搭建概率化决策服务：从单次 prefill 分布读出类型化决策

## 场景标签

`推理引擎` `图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L9: checkpoint as published and serves it through an OpenAI-compatible API.
> L76: * An inference engine specialized for a small set of checkpoints can be far
> L141: * **NVIDIA and ROCm are not supported.** This is a deliberately narrow engine for

## 星数曲线

```mermaid
xychart-beta
    title "landpai/cwick 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-21"]
    y-axis "stars" 260 --> 276
    line [261, 267, 268, 271, 275, 275]
```

2026-12-14 261 → 2026-12-21 275（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `d040c276aa46` · [字段定义](../../DATASET.md)*
