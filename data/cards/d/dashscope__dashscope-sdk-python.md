# dashscope/dashscope-sdk-python

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/dashscope/dashscope-sdk-python) · [官网](https://dashscope.github.io/dashscope-sdk-python/) · 组织维护 · 中文 README

**开发者调用阿里云百炼模型的官方 Python SDK**

阿里巴巴云 Model Studio（百炼/DashScope）的官方 Python 客户端，覆盖文本生成、多模态理解、嵌入、重排、图像/视频生成、语音合成与识别、微调、Agentic RL 等接口。2.0 版引入资源式客户端 `dashscope.Client()`，设计参考 OpenAI SDK 的人体工学：单一客户端持有共享连接池、能力以类型化资源挂载、响应为类型化对象、失败默认抛异常；支持 native/OpenAI/Anthropic 三种协议、同步与异步接口、流式输出与分页。1.x 公共接口在历史导入路径下保留。Python 3.9+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一客户端支持 native、openai、anthropic 三种线协议（protocol= 参数）
- 类型化响应与默认抛出的 DashScopeError 异常体系
- 同步/异步客户端同构，流式输出提供 text_stream 与 reasoning_stream
- 可选 extra 组：交互式 AI 助手、Agentic RL 任务提交与 reward/rollout 编写

## 适用场景

- 在 Python 应用中调用百炼平台的 qwen 系列等模型接口
- 将基于 OpenAI SDK 的代码迁移到阿里云 Model Studio
- 提交和编写 Agentic RL 的 reward/rollout 任务
- 开发需要流式输出与异步调用的模型应用

## 场景标签

 · 领域:LLM 基础设施/API 客户端

## 证据(README 行号)

> L7: The DashScope Python SDK is the official client for Alibaba Cloud Model Studio (Bailian), covering text generation, 
> L9: **Version 2.0** introduces a resource-style client — `dashscope.Client()` — modeled on the ergonomics of the OpenAI 

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-python 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-12", "2026-12-17", "2026-12-30"]
    y-axis "stars" 82 --> 86
    line [83, 84, 85, 84, 84]
```

2026-12-01 83 → 2026-12-30 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `2ba34669c0a1` · [字段定义](../../DATASET.md)*
