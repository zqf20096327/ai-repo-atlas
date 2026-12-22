# rtzr/tritony

⭐ 46 · Python · BSD-3-Clause · 推送 2026-12-18 · [GitHub](https://github.com/rtzr/tritony) · 个人维护

**为 Triton 推理服务器提供极简配置的异步客户端库**

面向使用 NVIDIA Triton Inference Server 的开发者，将官方客户端示例中繁琐的接入代码简化为短代码调用：只需提供 host:port 与模型名即可发起异步推理请求。基于 asyncio.Queue 生成异步请求，支持 async tritonclient 与模型切换，通过 TRITON_ASYNC_TASKS 等环境变量配置异步任务数。以 Python 包发布，要求 Python 3.12 以上，测试需配合运行中的 Triton 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 仅需 $host:$port 与 $model_name 两项配置
- 基于 asyncio.Queue 生成异步请求，支持 async tritonclient
- 支持模型切换与 TRITON_ASYNC_TASKS 环境变量配置

## 适用场景

- 为 Triton 上的模型批量发起异步推理请求
- 在多个模型之间切换客户端调用
- 用少量代码替代官方示例的冗长客户端配置

## 场景标签

 · 领域:机器学习推理基础设施

## 证据(README 行号)

> L1: # tritony - Tiny configuration for Triton Inference Server
> L26: - [x] Simple configuration. Only `$host:$port` and `$model_name` are required.

## 星数曲线

```mermaid
xychart-beta
    title "rtzr/tritony 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-23 46 → 2026-12-22 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e1b6cb425e23` · [字段定义](../../DATASET.md)*
