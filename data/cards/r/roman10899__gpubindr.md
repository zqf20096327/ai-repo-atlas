# roman10899/gpubindr

⭐ 3 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/roman10899/gpubindr) · 个人维护

**把 Kaggle/Colab 免费 GPU 汇聚成 OpenAI 兼容端点供 OpenCode 使用**

Python 编写的 CLI/TUI 路由工具：将多个 Kaggle（2×T4）与 Colab Free（1×T4）账号的免费 GPU 配额统一暴露为本地 OpenAI 兼容端点（127.0.0.1:18100/v1），供 OpenCode 或任意 OpenAI 客户端调用；远端以 llama-server 运行 GGUF 模型，经 Cloudflare/SSH 隧道转发。支持多账号配额池化与自动轮换、空闲自动关停、GGUF 私有数据集缓存、OpenCode 配置一键切换。需要 Python 3.11+、uv/pipx 及 Kaggle CLI；Colab 后端需 SSH 与系统 keyring。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号 Kaggle/Colab 配额池化与会话中自动轮换策略（most_remaining/soonest_refresh/priority）
- 本地固定端点 http://127.0.0.1:18100/v1 的 OpenAI 兼容代理，支持 SSE 流式与 JSON tool calling
- GGUF 权重经私有 Kaggle Dataset 缓存，0s 下载启动，按账号隔离
- 空闲自动关停、远程 Bearer 鉴权关停与 cloudflared 隧道 URL 热切换

## 适用场景

- 用 Kaggle 免费 GPU 额度为 OpenCode 提供本地编码模型端点
- 聚合多个账号配额延长模型使用时长
- 在 Colab 免费 T4 上按量化目录选择适配 VRAM 的 GGUF 模型

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Turn free Kaggle (`2× T4`) & Google Colab (`1× T4`) quotas into one fast, persistent OpenAI-compatible LLM endpoin
> L26: OpenCode / any OpenAI client
> L27:         │  http://127.0.0.1:18100/v1   (fixed URL, fixed model: gpu-router/uncensored)

## 星数曲线

```mermaid
xychart-beta
    title "roman10899/gpubindr 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d45f17eb1b00` · [字段定义](../../DATASET.md)*
