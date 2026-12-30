# ClaireMoonlit/codex-nvidia-proxy

⭐ 31 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/ClaireMoonlit/codex-nvidia-proxy) · 个人维护 · 中文 README

**让 Codex CLI/桌面版接入 NVIDIA NIM 免费模型的本地协议转换代理**

单文件 Node.js 本地代理，监听 127.0.0.1:15721，把 Codex 的 Responses API 请求全字段转换为 NVIDIA NIM 的 Chat Completions，支持流式（SSE）、三种工具调用往返、developer→system 角色映射与多轮托管 Web 搜索（Bing RSS/DuckDuckGo，上限 6 轮）。启动时自动接管并写入 ~/.codex/config.toml 与模型目录，退出还原；含视觉能力探测缓存、失效模型自动屏蔽、429/503 指数退避重试。需 Node.js 18+ 与免费 NIM API Key，零外部依赖。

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

- Responses ↔ Chat Completions 全字段协议转换，流式与非流式均支持
- 三种 Codex 工具（function、namespace 分组、apply_patch）正确往返
- 启动自动接管 config.toml 与模型目录，退出自动还原，硬杀后可用 --restore 恢复
- 零依赖单文件，仅用 Node.js 内置模块，无需 npm install

## 适用场景

- 在 Codex CLI/桌面版中直接选用 NVIDIA NIM 的免费对话模型
- 让 Codex 的编码代理运行在 DeepSeek/GLM/Kimi 等托管模型上
- 需要思考过程双通道输出与截断如实上报的透明转发链路

## 场景标签

 · 领域:LLM 基础设施/协议代理

## 证据(README 行号)

> L3: **用 NVIDIA NIM 的免费模型跑 Codex —— 一个本地的 Responses ↔ Chat Completions 协议转换桥。**
> L29: 代理启动时会自动接管 `~/.codex/config.toml`，把 `model_provider` 指向本地代理，把 NVIDIA 的模型写入 Codex 模型目录，并按上下文窗口写好 `model_context_wind
> L58: - **协议透明转换** — Codex Responses API 与 NVIDIA Chat Completions 之间的全字段映射，流式（SSE）与非流式都支持，思考过程和正文分离显示。

## 星数曲线

```mermaid
xychart-beta
    title "ClaireMoonlit/codex-nvidia-proxy 星数(近 3 点)"
    x-axis ["2026-12-01", "2026-12-28", "2026-12-30"]
    y-axis "stars" 29 --> 32
    line [30, 31, 31]
```

2026-12-01 30 → 2026-12-30 31（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `42fec14c34f5` · [字段定义](../../DATASET.md)*
