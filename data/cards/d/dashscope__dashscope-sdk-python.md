# dashscope/dashscope-sdk-python

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-10 · [GitHub](https://github.com/dashscope/dashscope-sdk-python) · [官网](https://dashscope.github.io/dashscope-sdk-python/) · 组织维护 · 中文 README

**阿里云百炼（DashScope）官方 Python SDK 客户端**

阿里巴巴云 Model Studio（百炼/DashScope）的官方 Python 客户端，覆盖文本生成、多模态理解、embedding、重排、图像/视频生成、语音合成与识别、微调、Agentic RL、应用调用等 API。2.0 版引入资源式客户端 `dashscope.Client()`，共享连接池、类型化响应与默认异常；一个客户端可通过 `protocol=` 以 native/OpenAI 兼容/Anthropic 兼容三种协议通信，保留 1.x 公开接口的历史导入路径。需 Python 3.9+ 与 API key。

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

- 单一客户端覆盖文本、多模态、音频、视频、agent、微调等 API
- 一个客户端支持 native/OpenAI/Anthropic 三种协议
- 类型化响应对象与默认异常抛出
- 同步/异步客户端接口一致，支持流式与分页

## 适用场景

- 在 Python 应用中接入百炼平台的模型调用
- 将现有 OpenAI 或 Anthropic 代码迁移到百炼
- 提交与编写 Agentic RL 奖励/rollout 任务

## 场景标签

 · 领域:LLM 基础设施/云服务 SDK

## 证据(README 行号)

> L7: The DashScope Python SDK is the official client for Alibaba Cloud Model Studio (Bailian), covering text generation, 
> L9: **Version 2.0** introduces a resource-style client — `dashscope.Client()` — modeled on the ergonomics of the OpenAI 

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-python 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-19", "2026-11-26", "2026-12-04", "2026-12-11"]
    y-axis "stars" 79 --> 85
    line [80, 81, 82, 83, 84, 84]
```

2026-11-12 80 → 2026-12-11 84（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `4a38ae50119d` · [字段定义](../../DATASET.md)*
