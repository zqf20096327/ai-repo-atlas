# JCarter97-work/hermes-multi-agent-showcase

⭐ 3 · Python · MIT · 推送 2026-12-29 · [GitHub](https://github.com/JCarter97-work/hermes-multi-agent-showcase) · 个人维护

**六代理 Hermes 模板：Grok 主推理、Gemini 日常、本地 Qwen 兜底**

一个六角色 Hermes agent 桌面的模板仓库（MIT，Python 3.10+ stdlib 运行）：Wren、Jobbsie、Bia、Ælfwyn、Pip、Comfy 各有固定职责。路由机制为 Gemini Flash 处理日常任务、Grok（经 xAI OAuth）承担多步规划与 JSON schema 修复并在 429 时保留上下文切换、本地 Qwen 30B（127.0.0.1:18434）作离线兜底；另含可选的 sister-bot 状态同步管道、_hop 限制与 secrets 扫描脚本。仓库只含模板与文档，不含密钥与真实配置。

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

- 三级模型链：Gemini → Grok (xai-oauth) → 本地 Qwen，429 时单次重试即切换且保留会话上下文
- 按角色定向路由：Jobbsie 固定 grok-4.7，Ælfwyn 用 Grok 做 Blender JSON 修复
- scripts/simulate_429.py 可在本地模拟限流并验证切换，doctor.py 扫描密钥字符串
- sister-bot 状态同步管道为可选项，由操作者控制且不入 git

## 适用场景

- 搭建按任务难度分层路由的多 agent 工作台
- 验证云端模型限流后的上下文保留切换流程
- 为 Blender/ComfyUI 等本地工具链配置带兜底的 agent

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L8: A template of a **six-agent Hermes** desk. **Grok is the high-reasoning engine** for long tool chains. Gemini handle
> L64: Each bot still has a chain: Gemini (spread ids) → Grok via xAI OAuth → local Qwen. Retries stay at 1 so a 429 **swi
> L176: - Hermes Agent

## 星数曲线

```mermaid
xychart-beta
    title "JCarter97-work/hermes-multi-agent-showcase 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-31 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `f8cbecf4081e` · [字段定义](../../DATASET.md)*
