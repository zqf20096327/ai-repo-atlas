# BartWojtowicz/videopython

⭐ 20 · Python · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/BartWojtowicz/videopython) · [官网](https://videopython.com/) · 个人维护

**给 Python 开发者与 AI agent 的结构化本地视频剪辑库**

以 Pydantic 模型/JSON 计划表示剪辑结构，在解码前校验尺寸、时序与操作约束，通过流式解码-特效-编码管线渲染并保持帧缓冲有界，支持长视频。剪辑计划可来自代码、LLM 或 MCP 客户端；本地 AI 功能（转录、场景理解、生成、配音、自动剪辑）经可选 extras 加载，不依赖云端推理 API。核心编辑不安装 PyTorch 等模型运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 结构化剪辑：segments 与 operations 为带 JSON Schema 的 Pydantic 模型
- 渲染前校验，流式管线保持有界内存
- 本地 AI：转录、检测、场景理解、生成、配音、自动剪辑
- 内置 MCP server，向 agent 暴露分析/规划/校验/渲染工具

## 适用场景

- 用 Python 代码或 JSON 计划程序化剪辑视频
- 让 LLM/MCP agent 生成剪辑计划并由本地引擎渲染
- 离线做视频转录、配音与自动剪辑，不调用云端 API

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L26: - **Local AI** — add transcription, scene understanding, generation, dubbing, and
> L62: Core editing does not install PyTorch or other model runtimes. AI dependencies load only

## 星数曲线

```mermaid
xychart-beta
    title "BartWojtowicz/videopython 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-27 20 → 2026-12-26 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `00c613b619b1` · [字段定义](../../DATASET.md)*
