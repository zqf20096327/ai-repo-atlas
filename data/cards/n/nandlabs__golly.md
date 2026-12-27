# nandlabs/golly

⭐ 20 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/nandlabs/golly) · [官网](https://golly.nandlabs.io) · 组织维护

**面向企业级 Go 开发的模块化通用工具库集合**

自包含的 Go 工具包集合，目标是企业场景下的可复用工具，尽量减少外部依赖。核心包覆盖 CLI 构建、线程安全集合、配置与错误处理、HTTP 客户端（重试/熔断/鉴权）、REST 服务器与路由、WebSocket、消息生产消费接口、JSON/XML/YAML 编解码、UUID/semver 等；另含 provider 无关的 GenAI/LLM 接口包（genai），通过 go get 安装，API 文档发布在 pkg.go.dev。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- genai 包提供 provider 无关的 GenAI/LLM 接口，带 prompt 模板与多部分消息
- HTTP 客户端与 WebSocket 支持重试、熔断与自动重连
- secrets 包支持密钥轮换与 AWS/GCP/Vault 多云凭据存储
- 提供 AWS/GCP/Vault 三个独立云集成仓库

## 适用场景

- 在 Go 企业项目中复用 HTTP 路由、客户端与配置管理等基础能力
- 用统一接口接入 OpenAI、Claude、Ollama 调用 LLM
- 集中管理多云环境的加密凭据与密钥轮换

## 场景标签

 · 领域:开发工具/编程语言库

## 证据(README 行号)

> L22: Golly is a self-contained toolkit of common utilities for the Go programming language, designed to simplify and enh
> L73: |genai|Provider-agnostic GenAI/LLM interface with prompt templates and multi-part messages|
> L74: |genai/impl|OpenAI, Claude, and Ollama provider implementations|

## 星数曲线

```mermaid
xychart-beta
    title "nandlabs/golly 星数(近 2 点)"
    x-axis ["2026-11-28", "2026-12-27"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-28 20 → 2026-12-27 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `38b69d9e6844` · [字段定义](../../DATASET.md)*
