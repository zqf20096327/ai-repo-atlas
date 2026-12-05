# dashscope/dashscope-sdk-python

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/dashscope/dashscope-sdk-python) · [官网](https://dashscope.github.io/dashscope-sdk-python/) · 组织维护 · 中文 README

**面向开发者的阿里云百炼 DashScope 官方 Python SDK**

阿里云 Model Studio（百炼）的官方 Python 客户端，覆盖文本生成、多模态理解、embedding、重排、图像/视频生成、语音合成与识别、微调、Agentic RL 等接口。2.0 采用资源式客户端设计，单客户端共享连接池，能力以类型化资源挂载；支持 native/openai/anthropic 三种协议切换、同步与异步接口、流式输出、分页、类型化响应与异常体系；保留 1.x 兼容路径。Python 3.9+，通过 pip 安装。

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

- 单客户端持有连接池，能力以 client.chat/images/audio 等类型化资源暴露
- protocol= 可切换 native/openai/anthropic 三种线协议，响应保持同一类型化形状
- 流式输出提供 text_stream 与 reasoning_stream，支持增量与快照两种模式
- 提供 pip 可选扩展组安装内置交互式 AI 助手（含语音、摄像头输入）

## 适用场景

- 在 Python 应用中调用百炼平台的文本、多模态与语音接口
- 将现有 OpenAI 或 Anthropic 代码迁移到 DashScope 兼容模式
- 对通义千问等模型做微调与 Agentic RL 训练任务管理

## 场景标签

`微调` · 领域:训练与推理

## 证据(README 行号)

> L7: The DashScope Python SDK is the official client for Alibaba Cloud Model Studio (Bailian), covering text generation, 
> L9: **Version 2.0** introduces a resource-style client — `dashscope.Client()` — modeled on the ergonomics of the OpenAI 

## 星数曲线

```mermaid
xychart-beta
    title "dashscope/dashscope-sdk-python 星数(近 6 点)"
    x-axis ["2026-11-11", "2026-11-13", "2026-11-19", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 79 --> 85
    line [80, 81, 82, 83, 84, 84]
```

2026-11-11 80 → 2026-12-05 84（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dd01c8262571` · [字段定义](../../DATASET.md)*
