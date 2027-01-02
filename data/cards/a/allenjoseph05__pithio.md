# allenjoseph05/pithio

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/allenjoseph05/pithio) · [官网](https://pithio.dev) · 个人维护

**为 AI 编码代理压缩工具输出的本地上下文压缩工具**

pithio 在模型读取前缩短 agent 从终端、API、网页与连接工具获得的输出：内置小型嵌入模型按当前问题对段落打分，保留相关部分并注明省略内容，原文以句柄形式存储在本机，可用 pithio more/grep/q 精确取回。通过 hook 接入 Claude Code、Codex、Cursor、Antigravity、OpenCode 等编码代理，也提供 Python/Node SDK 包装与 MCP 网关、本地代理模式。全部在本地运行，不外发数据；输出标注 lossless/repeats only/focused 三级说明，输出不大于输入且确定性一致以维持提示缓存。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按问题相关的上下文压缩，内置嵌入模型本地打分、无需下载
- 原文本地存储，pithio more/grep/q/recall 按句柄精确取回细节
- 多种接入方式：agent hook、Python/Node SDK、MCP 网关、本地 API 代理
- 提供公开基准测试数据并附逐题结果文件

## 适用场景

- 降低 Claude Code、Codex 等编码代理的工具输出 token 消耗
- 在自己的 AI 应用中通过 SDK 包装 Anthropic/OpenAI 客户端压缩工具结果
- 从被总结的长会话中按词找回此前的确切细节
- 离线/隐私敏感环境下使用不外发数据的代理工具链

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L14: pithio shortens what your agents read from terminals, APIs, web pages and connected tools, before the model reads i
> L55: From each agent's next session, its tool outputs are shortened. `pithio setup codex` (or `claude-code`, `cursor`,
> L108: MCP: list your servers in the config and connect your client to `pithio serve --config PATH`. Any shell command:

## 星数曲线

```mermaid
xychart-beta
    title "allenjoseph05/pithio 星数(近 15 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 33
    line [5, 13, 16, 19, 20, 21, 22, 24, 23, 26, 27, 28, 30, 31, 31]
```

2026-12-06 5 → 2027-01-02 31（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `de0138686c8b` · [字段定义](../../DATASET.md)*
