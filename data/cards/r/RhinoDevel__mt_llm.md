# RhinoDevel/mt_llm

⭐ 16 · C++ · MIT · 推送 2026-11-18 · [GitHub](https://github.com/RhinoDevel/mt_llm) · 个人维护

**纯 C 接口封装 llama.cpp 的单用户 LLM 推理库**

面向 Linux 与 Windows 的 C++ 库，提供纯 C 接口调用 llama.cpp 推理引擎，面向单用户 LLM 推理场景。通过简化配置参数和简单的 init/query/reset/deinit 函数降低使用门槛，支持嵌入向量生成、重排序打分、token 回调与停止控制、基于 RAM 的状态快照、数字 0-9 的下一 token 概率获取（忽略采样，用于分类），并自动处理含系统提示的聊天模板。通过 git clone 获取源码，Windows 需用 Visual Studio 编译静态库，可选 CUDA 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯 C 接口封装 llama.cpp，提供简化配置与 init/query/reset/deinit 函数
- 支持嵌入向量、重排序打分、LLM 状态快照（RAM）
- 回调机制控制推理停止并可获取 0-9 数字 token 概率用于分类
- 自动处理聊天提示模板，支持整段对话插入上下文

## 适用场景

- 在 C 项目中集成单用户本地 LLM 推理
- 用嵌入模型生成向量或用重排序模型打分
- 通过数字 token 概率做简单分类任务
- 搭建 STT -> LLM -> TTS 语音对话流水线

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: **mt_llm** is a C++ library for Linux and Windows that offers a pure C interface
> L9: **mt_llm** is intended to be used for single-user LLM inference.

## 星数曲线

```mermaid
xychart-beta
    title "RhinoDevel/mt_llm 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-01 16 → 2026-12-30 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7b5212382aa4` · [字段定义](../../DATASET.md)*
