# DecartAI/decart-python

⭐ 24 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/DecartAI/decart-python) · [官网](https://docs.platform.decart.ai/sdks/python) · 组织维护

**Decart AI 模型的 Python SDK：接入实时视频与编辑 API**

面向 Decart 平台模型的官方 Python SDK，异步优先。提供队列 API 提交视频编辑任务并轮询结果、实时会话客户端（含 fast 模式，指定 lucy 系列模型在美区以 2 倍费率换取更低延迟）、以及短生命周期客户端令牌的签发与离线 JWKS 验证（verify extra 引入 PyJWT + cryptography）。安装用 uv 或 pip，附 Gradio 交互测试 UI 覆盖视频编辑、restyle 与令牌功能，需平台 API key 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 队列 API 提交视频编辑任务并支持手动轮询
- 实时会话 fast 模式与速度档位声明（supported_speeds）
- 客户端令牌签发与离线 Ed25519 JWKS 验证
- 内置 Gradio 测试 UI 免代码测试 SDK 功能

## 适用场景

- 在 Python 后端接入 Decart 模型做视频编辑与 restyle
- 为前端应用签发并离线验证短生命周期客户端令牌
- 搭建低延迟实时视频会话并测试各模型功能

## 场景标签

`视频生成` `图像生成` · 领域:内容生成

## 证据(README 行号)

> L3: A Python SDK for Decart's models.
> L40: async with DecartClient(api_key=os.getenv("DECART_API_KEY")) as client:

## 星数曲线

```mermaid
xychart-beta
    title "DecartAI/decart-python 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-12", "2026-12-20"]
    y-axis "stars" 20 --> 25
    line [21, 22, 23, 24, 24]
```

2026-11-21 21 → 2026-12-20 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `03e350d1e1a7` · [字段定义](../../DATASET.md)*
