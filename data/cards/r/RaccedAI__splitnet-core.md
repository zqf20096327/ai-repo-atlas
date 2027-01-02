# RaccedAI/splitnet-core

⭐ 4 · Go · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/RaccedAI/splitnet-core) · [官网](https://splitnet.org/) · 个人维护

**让普通电脑分担切片，共同运行单机放不下的大模型**

以 Go 编写的分布式推理系统：把一个 GGUF 模型切成多层切片，分布到多台机器的 GPU 上运行，通过 P2P/UDP 直连或 bridge 中继传递隐藏状态，用户经浏览器 Chat 或 OpenAI 兼容 API（:8080/v1）与整个模型交互。节点分 server/bridge/consumer 角色，带 admin token 与 authorized_keys 的接入审批机制，提供 web UI 可视化各切片所在机器与耗时。当前为 alpha，命令、协议与磁盘布局可能变动；无 ggml 时仅能做文件种子。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 模型分层切片跨机运行，单机放不下的模型可多机合跑
- 提供 OpenAI 兼容 API 与浏览器 Chat 两种交互入口
- P2P UDP 直连，直连不通时由 bridge 中继
- 健康检查接口列出缺失层，web UI 展示每切片执行机器与耗时

## 适用场景

- 在笔记本加台式机的组合上跑超出单机显存的模型
- 在自己的多台机器间组一个可信的模型推理网络
- 通过 OpenAI 兼容 API 接入现有调用方

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L11: splitnet runs one language model across public community network or computers
> L76: The **server** turns your prompt into tokens and asks the **bridge** to
> L78: runs its slice on a GPU. In this example, the model spans three machines:

## 星数曲线

```mermaid
xychart-beta
    title "RaccedAI/splitnet-core 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `56574e6de9a2` · [字段定义](../../DATASET.md)*
