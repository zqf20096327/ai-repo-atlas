# nyroway/nyro

⭐ 200 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/nyroway/nyro) · 组织维护

**本地 AI 网关：让 AI 编码工具接入任意模型提供商**

Nyro 是一个可自托管的本地 AI 网关，部署在 AI 工具与模型提供商之间，实时做协议转换：OpenAI、Anthropic、Gemini 三种协议的入口与出口互译，Claude Code、Codex CLI、Gemini CLI、OpenCode 及任意使用这些 SDK 的客户端无需改代码即可路由到任意后端模型。提供桌面应用（macOS/Windows/Linux）与独立服务器二进制两种形态，附带路由管理、精确/语义缓存、健康检查故障转移、按 key 配额、请求日志与用量统计，API key 与请求均留在本地。多副本部署需共享 PostgreSQL/MySQL 数据库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- OpenAI / Anthropic / Gemini 三协议入口与出口互译，含 SSE 流式与工具调用格式归一化
- 虚拟模型路由：加权负载均衡、优先级故障转移、连续 3 次失败标记不健康并 30s 自动恢复
- 精确缓存与基于嵌入相似度的语义缓存，支持流式响应重放
- CLI 工具一键配置同步（检测已安装工具、生成配置并自动备份原配置）

## 适用场景

- 让 Claude Code / Codex CLI 等编码工具统一走自选的模型后端
- 切换模型或提供商时不重新配置各客户端工具
- 多副本生产部署集中管理 API key、路由与用量

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L12: Nyro is a local AI gateway that sits between your AI tools and model providers. It translates protocol formats on t
> L23: Nyro ships as a **desktop app** (macOS / Windows / Linux) and a **standalone server binary** for headless and self-

## 星数曲线

```mermaid
xychart-beta
    title "nyroway/nyro 星数(近 4 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-19", "2026-12-07"]
    y-axis "stars" 197 --> 201
    line [198, 199, 200, 200]
```

2026-11-07 198 → 2026-12-07 200（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `32e20f3d26ea` · [字段定义](../../DATASET.md)*
