# huggingface/swift-huggingface

⭐ 181 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/huggingface/swift-huggingface) · [官网](https://huggingface.co/docs/hub/index) · 组织维护

**Swift 开发者的 Hugging Face Hub 与推理 API 客户端**

官方 Swift 客户端库，封装 Hugging Face 两类 API：Hub API 用于管理模型、数据集与仓库（含缓存目录、分页遍历、文件下载、门控模型申请、Space 日志流），Inference Providers API 用于运行聊天补全、文本生图等 AI 任务。通过 Swift Package Manager 分发，支持 Apple 各平台与 Linux；提供 token 环境变量自动探测与独立的 OAuth 产品；Xet 支持以可选 package trait 提供。附端点覆盖清单，标注已实现与未实现项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 封装 Hub API：模型/数据集/Spaces/集合/论文/组织/讨论等端点，附覆盖清单
- 多方式认证：环境变量自动探测 token，另有独立 OAuth 产品
- 分页支持 Link 头惰性遍历，支持取消与同 revision 分页
- 可选 Xet trait 提供 bucket 与 Xet 下载能力

## 适用场景

- 在 iOS/macOS 应用中直接调用 Hugging Face 推理 API 生成文本或图片
- 用 Swift 管理模型/数据集仓库、文件与访问权限
- 为 Swift 应用集成 HF 用户 OAuth 登录

## 场景标签

 · 领域:AI 基础设施/客户端 SDK

## 证据(README 行号)

> L3: A Swift client for Hugging Face, providing access to both
> L6: the Inference Providers API
> L7: for running AI tasks like chat completion, text-to-image generation, and more.

## 星数曲线

```mermaid
xychart-beta
    title "huggingface/swift-huggingface 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-31", "2027-01-01"]
    y-axis "stars" 179 --> 182
    line [181, 180, 181, 181]
```

2026-12-02 181 → 2027-01-01 181（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `26f64cdf6244` · [字段定义](../../DATASET.md)*
