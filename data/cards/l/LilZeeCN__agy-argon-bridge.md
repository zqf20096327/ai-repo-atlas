# LilZeeCN/agy-argon-bridge

⭐ 20 · Python · MIT · 推送 2026-11-11 · [GitHub](https://github.com/LilZeeCN/agy-argon-bridge) · 个人维护 · 中文 README

**把 Antigravity CLI 桥接到 Vertex AI 的本地代理服务**

本地反向流式桥接服务（Python 3.10+，MIT，v1.4.0），将 Antigravity CLI（agy）的请求转换为 Vertex AI 协议并通过 OAuth/ADC 调用 Gemini 系模型。机制包括：URL-Safe 到标准 Base64 的转换、240s 长超时看门狗、SSE 心跳保活、TCP 半开死锁自愈重试；支持 TARGET_MODEL 环境变量切换模型，以及基于 usageMetadata 实时计费、$285 熔断自动切号的多账号池轮转。install.sh 创建独立 venv 并注册 macOS launchd 常驻服务监听 127.0.0.1:8050。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 协议转换：将 agy 的 API 格式转为 Vertex AI OAuth/ADC 鉴权调用
- 多账号池实时计费与 $285 熔断自动切换（AccountPoolManager）
- 240s 长超时看门狗与 20s SSE 心跳保活
- URL-Safe Base64 自动补齐为 Go 标准库可解析格式

## 适用场景

- 用 Google Cloud 300$ 赠金抵扣 agy CLI 的 Gemini 调用
- 多账号间自动切换避免单账号赠金耗尽或 429 限流
- 大图多模态长思考任务防止连接被提前掐断
- 切换 gemini-4-carbon/argon/flash 等不同 Vertex AI 模型

## 场景标签

 · 领域:LLM 基础设施/接入代理

## 证据(README 行号)

> L23: 1. **协议与鉴权断层**：`agy` 客户端只支持面向 AI Studio 的 API 格式，不支持 Google Cloud Vertex AI 的企业级 OAuth/ADC（Application Default Cred
> L28: **`agy-argon-bridge`** 正是为解决上述所有痛点而生的本地企业级反向流式桥接服务：**零侵入、自动转换协议、240s 深度思考防断守护、心跳保活自愈、全自动抵扣 GCP 300$ 赠金！**
> L127: ## 🎛 灵活切换模型（不仅是 Argon！）

## 星数曲线

```mermaid
xychart-beta
    title "LilZeeCN/agy-argon-bridge 星数(近 3 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-12-21"]
    y-axis "stars" 18 --> 21
    line [19, 20, 20]
```

2026-11-22 19 → 2026-12-21 20（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `cec1cecdfbed` · [字段定义](../../DATASET.md)*
