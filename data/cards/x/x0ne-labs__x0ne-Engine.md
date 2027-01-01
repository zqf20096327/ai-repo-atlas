# x0ne-labs/x0ne-Engine

⭐ 10 · Rust · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/x0ne-labs/x0ne-Engine) · [官网](https://x0ne.co/engine) · 组织维护

**硬件隔离 VM 中运行开源模型的机密计算推理服务器**

以 Rust 编写的 LLM 推理服务器，提供 OpenAI 兼容 API 与自有 GPU 引擎 x0ne Core，运行于用户自有 Google Cloud 项目内的机密虚拟机（支持 Intel TDX 等硬件）。客户端先校验 TDX quote、VM 启动镜像、NVIDIA 对 GPU 的判定与模型摘要，再经 TLS 绑定证明发送会话密钥，每条回答携带 VM 内签名的回执。当前为 beta：尚无端到端机密会话，可用的有证明校验测试、模型下载校验（x0ne pull/verify）与经 x0ne proxy 的托管模型。仅支持 Linux x86_64（glibc）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 远程证明：校验 TDX quote、启动镜像、GPU 判定与模型摘要后才发送会话密钥
- OpenAI 兼容 API，自有 GPU 引擎 x0ne Core
- 模型文件逐个 SHA-256 校验（x0ne pull/verify）
- 安装脚本经签名校验清单逐级验证后才执行

## 适用场景

- 在硬件隔离环境中运行开源模型并核验服务器身份
- 通过 OpenAI 客户端接入经代理加密的托管模型
- 验证远端节点证明文件的真实性与抗篡改性

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L12: x0ne Engine is an open-source LLM inference server for confidential computing, written in Rust, with
> L13: an OpenAI-compatible API and its own GPU engine, x0ne Core. It runs on confidential GPUs
> L25: > **Beta.** x0ne Engine is not end-to-end confidential yet, and `x0ne cloud`

## 星数曲线

```mermaid
xychart-beta
    title "x0ne-labs/x0ne-Engine 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `6f5c4533c87d` · [字段定义](../../DATASET.md)*
