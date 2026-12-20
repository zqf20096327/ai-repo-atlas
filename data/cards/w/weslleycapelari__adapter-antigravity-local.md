# weslleycapelari/adapter-antigravity-local

⭐ 23 · TypeScript · MIT · 推送 2026-10-29 · [GitHub](https://github.com/weslleycapelari/adapter-antigravity-local) · 个人维护

**把本地 Google Antigravity (agy) agent 接入 Paperclip AI 的适配器**

一个 TypeScript 编写的 npm 包，作为 Paperclip AI 与本地 Google Antigravity CLI (`agy`) 之间的适配器：解析 `stream-json` 事件流、控制推理努力档位、跟踪工具/MCP/子代理生命周期，提供多账号配额池化、5 小时/7 天滚动窗口记账、429 限流自动切换与技能目录挂载，并向上游回报 token 用量与成本估算。开发者将其安装到 `~/.paperclip/extensions` 后，可在 Paperclip Agent 配置中以 JSON schema 指定模型、effort、账号、超时等参数。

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

- 解析 `stream-json` 事件（init/tool_call/thinking/result 等）并做增量 token 检查点
- 多账号配额池化：profile 轮换、Cloud Code API 配额内省、5h/7d 滚动窗口记账
- 限流自动切换与过期会话自动恢复
- 零依赖诊断探针：检测可执行文件、目录权限、API key 与 hello probe

## 适用场景

- 在 Paperclip AI 中运行本地 Antigravity (agy) agent
- 多账号轮换规避 CLI 限流并追踪配额消耗
- 为 Paperclip 挂载自定义 agent 技能目录（含 Windows 无管理员权限环境）

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L9: An enterprise-grade, high-performance **Paperclip AI** adapter engineered for modern **Google Antigravity** (`agy` C
> L11: This adapter serves as a robust, fully typed, production-ready integration supporting the modern Antigravity CLI ar
> L16: - **🧠 Reasoning / Thinking Effort Control**: Full support for `--effort` levels (`low`, `medium`, `high`, `xhigh`, 

## 星数曲线

```mermaid
xychart-beta
    title "weslleycapelari/adapter-antigravity-local 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-26", "2026-12-15", "2026-12-20"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 23, 23]
```

2026-11-21 22 → 2026-12-20 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c14c593fdf57` · [字段定义](../../DATASET.md)*
