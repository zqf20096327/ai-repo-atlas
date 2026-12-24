# landpai/cwick

⭐ 275 · C · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/landpai/cwick) · [官网](https://www.landpai.cn/?lang=en) · 个人维护 · 中文 README

**在 Apple Silicon Mac 上运行完整未剪枝大模型检查点的 C 推理引擎**

纯 C 实现的端侧推理引擎，读取原始发布的检查点（18–475 GiB）不做量化转换，通过 OpenAI 兼容 API 与异步任务 API 服务文本、图像、视频、音乐与语音共十四个特定检查点；利用 SSD 流式读取与内存规划在 128 GiB 机器上运行超过内存的 MoE 模型。单一二进制，仅链接 macOS 系统框架，无 Python 依赖；同一时间常驻一个模型，可通过 /v1/models/switch 热切换。项目声明整个引擎由 AI agent 在优化-编译-部署-反馈循环中从零编写。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 完整运行检查点：不剪枝专家、不降低 top-k、不做运行时转换
- SSD 作为内存层级的一部分，233–475 GiB 权重可流式运行于 128 GiB 内存
- OpenAI 兼容 API 加上基于预填充分布的决策服务接口
- 内置 Web 控制台与 /v1/metrics 监控，Metal 后端为 Apple Silicon 默认

## 适用场景

- 在 Mac 上本地部署未剪枝的开源 MoE 大模型
- 通过兼容 OpenAI 的 API 为应用提供文本/图像/视频/音乐生成能力
- 把已部署模型作为概率决策服务输出结构化判定

## 场景标签

`推理引擎` `多模态` · 领域:感知与多模态

## 证据(README 行号)

> L9: checkpoint as published and serves it through an OpenAI-compatible API.
> L79: * An inference engine specialized for a small set of checkpoints can be far
> L121: * **Apple Silicon**, with 128 GiB as the design point. The planner reads the

## 星数曲线

```mermaid
xychart-beta
    title "landpai/cwick 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-24"]
    y-axis "stars" 260 --> 276
    line [261, 267, 268, 271, 275, 275]
```

2026-12-14 261 → 2026-12-24 275（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `c1d99aa81ddd` · [字段定义](../../DATASET.md)*
