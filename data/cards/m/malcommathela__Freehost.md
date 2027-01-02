# malcommathela/Freehost

⭐ 4 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/malcommathela/Freehost) · 个人维护

**把 Google Colab GPU 变成本地 AI 后端给编码 Agent 使用**

FreeHost 是一个本地优先的编排层：将 Google Colab 的 GPU 运行时封装为本机 127.0.0.1 上的 OpenAI 兼容与 Anthropic 兼容端点，处理 Colab 运行时生命周期、SSH-over-WebSocket 隧道、令牌鉴权与协议翻译；OpenCode、Claude Code 等外部 Agent 工具无需改动即可接入。默认模型 Qwen2.5-3B-Instruct 从 Hugging Face 下载。要求 WSL2/Linux/macOS、Python 3.10+ 与具备 Colab GPU 的 Google 账号；免费层运行时可能随时被终止，官方推荐付费算力余额以维持 SSH 使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `gpu-8g` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 提供 OpenAI 兼容与 Anthropic 兼容的本地 API 端点
- 控制平面与推理数据平面分离，随机 bearer token 鉴权，仅绑定 loopback
- 运行时状态机（starting→ready）与有界自动恢复，中断请求返回 502 而非静默补全
- 为 OpenCode 安装插件实现提示触发的 ensure-ready 自动启动

## 适用场景

- 让 OpenCode / Claude Code 使用 Colab 免费 GPU 跑本地模型
- 在没有付费 API key 的情况下为编码 Agent 提供推理后端
- 在笔记本上通过本地端点测试不同 Qwen 模型

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L30: FreeHost is a model backend and compute-orchestration layer for existing AI
> L35: and user experience. FreeHost provides the local API, runtime selection, Colab

## 星数曲线

```mermaid
xychart-beta
    title "malcommathela/Freehost 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-23 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `c8059ce5e2cf` · [字段定义](../../DATASET.md)*
