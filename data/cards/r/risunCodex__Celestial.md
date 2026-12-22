# risunCodex/Celestial

⭐ 3 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/risunCodex/Celestial) · 个人维护

**为 Antigravity IDE 做 MITM 代理的桌面路由器，转换请求方言并显示配额**

基于 Tauri v2（Rust + TypeScript）的桌面端 MITM 代理，拦截 Antigravity IDE 对 googleapis 云端点的请求，将 agentic 请求翻译为四种上游 API 线格式（OpenAI Chat/Responses、Anthropic Messages、Gemini Native），保留工具调用与 SSE 流式；提供 WebSearch 多后端自动回退、请求/响应流量检查（tokens/TPS/TTFT）以及实时读取账户配额。启动时自动改写 hosts 与绑定 443 端口，需管理员/root 权限，退出时恢复；README 声明仅限本地调试研究用途、非官方项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 4 种上游线格式翻译器，保留多轮工具调用与 SSE 流式
- WebSearch 多后端链式自动回退（含免 key 公共 MCP）
- 流量检查器展示 tokens IN/OUT/CACHED、TPS、TTFT
- 实时读取活跃账户与逐模型配额表

## 适用场景

- 让 Antigravity IDE 的请求路由到自选的外部 LLM API
- 检查 IDE 与上游之间的请求/响应流量与 token 用量
- 实时查看 Gemini/Claude 账户池与逐模型配额余量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L10: **Celestial** is a lightweight desktop MITM proxy and dialect router for **Antigravity IDE**. It transparently inte
> L22: - **4 Upstream Wire Translators**:
> L26:  - **Gemini Native** (`/v1beta/models/...`)

## 星数曲线

```mermaid
xychart-beta
    title "risunCodex/Celestial 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-13", "2026-12-16", "2026-12-22"]
    y-axis "stars" 2 --> 5
    line [3, 4, 3, 3]
```

2026-12-06 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `f9ae88fac922` · [字段定义](../../DATASET.md)*
