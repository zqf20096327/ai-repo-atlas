# BerkeOruc/oplire

⭐ 73 · Rust · MIT · 推送 2026-12-06 · [GitHub](https://github.com/BerkeOruc/oplire) · [官网](https://berkeai.com) · 个人维护

**把 Anthropic Messages 请求转换到 OpenAI 上游的本地代理工具**

oplire 是 Rust 编写的命令行代理，将 Anthropic Messages 格式请求桥接到用户选择的 OpenAI Chat Completions 上游，支持流式文本、客户端工具调用与图像输入，可选接入 Cloudflare WARP。安装方式包括各平台预编译二进制或源码编译（需 Rust 1.88+、C 工具链与 CMake）。桥接仅监听回环地址且不对本地客户端鉴权；OpenCode 自带的免费模型不能通过该桥接使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 Anthropic Messages 请求转换为 OpenAI Chat Completions 上游
- 支持流式文本、客户端工具调用与图像输入
- 提供 Linux/Windows/macOS 预编译二进制与源码编译两种安装途径
- 内置可选的 Cloudflare WARP 状态/连接/断开命令

## 适用场景

- 在支持 OpenAI 接口的本地推理服务前使用 Claude Code
- 让只发 Anthropic 格式请求的客户端接自定义上游
- 配合 Cloudflare WARP 管理出口网络

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: oplire translates Anthropic Messages requests to an OpenAI Chat Completions upstream you choose. It supports streami
> L32: Start an inference API you are authorized to use. It must serve `POST /v1/chat/completions`; model discovery also n

## 星数曲线

```mermaid
xychart-beta
    title "BerkeOruc/oplire 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-28", "2026-12-07", "2026-12-08"]
    y-axis "stars" 62 --> 74
    line [63, 64, 63, 64, 65, 66, 67, 68, 69, 70, 71, 72, 73, 73]
```

2026-11-08 63 → 2026-12-08 73（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `e10c8abed6d3` · [字段定义](../../DATASET.md)*
