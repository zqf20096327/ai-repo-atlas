# tickernelz/opencode-mem

⭐ 1,921 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/tickernelz/opencode-mem) · [官网](https://opencode-mem.zhafron.my.id) · 个人维护

**为 OpenCode 编码 agent 提供本地向量库持久记忆的插件**

OpenCode 插件，通过内嵌 Turso/libSQL 向量数据库让编码 agent 跨会话保留长期上下文：会话空闲时由后台 AI 请求抽取项目记忆，并在后续对话中将相关记忆与用户画像注入模型上下文。支持凭据脱敏、`<private>` 标签与可选静态加密；记忆管理提供去重、可恢复回收站与 export/import/migrate。嵌入默认本地 CPU 运行（12+ 模型），也可用 OpenAI 兼容 API；提供 Web UI。musl Linux 与 Intel Mac 缺少数据库绑定，Windows 多会话共享受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内嵌 Turso/libSQL 向量检索，无需独立向量数据库
- 自动记忆捕获与召回注入（chatMessage）及跨项目用户画像
- 捕获前凭据脱敏：API key、AWS 密钥、PEM 私钥等格式识别
- 本地 CPU 嵌入（无需 GPU）或任意 OpenAI 兼容嵌入 API

## 适用场景

- 让 OpenCode 编码 agent 在新会话中保留此前项目的技术决策
- 跨项目沉淀个人编码偏好与工作流画像
- 在本地离线环境下以 CPU 运行 agent 记忆功能

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: A persistent memory system for AI coding agents that enables long-term context retention across sessions using loca
> L18: - **Local database:** embedded Turso/libSQL with native vector search, stored under `storagePath`. No separate vect
> L23: - **Multi-provider AI support:** any provider configured in OpenCode (`opencodeProvider` / `opencodeModel`), or a m

## 星数曲线

```mermaid
xychart-beta
    title "tickernelz/opencode-mem 星数(近 26 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 1767 --> 1935
    line [1810, 1781, 1839, 1849, 1856, 1857, 1858, 1860, 1863, 1869, 1871, 1876, 1880, 1879, 1883, 1884, 1885, 1888, 1895, 1897, 1898, 1902, 1905, 1909, 1920, 1921]
```

2026-11-02 1,810 → 2026-12-05 1,921（+111）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `5ea38cb94978` · [字段定义](../../DATASET.md)*
