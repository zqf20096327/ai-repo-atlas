# ymh0000123/dsh-client-masquerade

⭐ 15 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/ymh0000123/dsh-client-masquerade) · 个人维护 · 中文 README

**让自定义 provider 伪装成 Claude Code/Codex 客户端的 DSH 插件**

DeepSeek Harness（DSH）的插件：把伪造的客户端身份请求头写入用户配置的 llm-pi-ai provider，使其在按请求头/请求体识别客户端的中转网关处表现为 Claude Code 或 Codex 客户端。提供 claude-code、codex、custom 三种预设，覆盖 UA、请求体指纹（metadata、身份 system 块、哨兵工具）注入，含设置页、mask_client 模型工具与 test 动作区分网关拒绝原因。需对宿主的 pi-ai 适配器等包应用运行时补丁，支持 DSH 0.1.x 与 0.2.x 双版本锚点自适应；动态插件方式仅支持 0.1.x，卸载插件不会自动还原补丁。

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

- claude-code/codex/custom 三种伪装预设，随每次请求发送身份头
- 请求体伪装注入 Claude Code 指纹（metadata.user_id、system 块、Glob/Grep/Read 哨兵工具）
- 三个幂等运行时补丁，一份代码自适应 DSH 0.1.x 与 0.2.x 锚点
- mask_client test 动作按路线状态区分 401/400/429 等拒绝原因

## 适用场景

- 让 DSH 中配置的自定义模型经按客户端身份校验的中转网关调用
- 排查网关 429/503 是排队还是请求体校验被拒
- 在 DSH 0.1.x 与 0.2.x 之间共用同一插件配置

## 场景标签

 · 领域:LLM 基础设施/网关接入工具

## 证据(README 行号)

> L3: **DeepSeek Harness 插件：让自定义模型伪装成 Claude Code / Codex 客户端**
> L6: 一些网关（如 agentrouter、claude-code-router 类代理）按请求头识别客户端并据此路由或放行。本插件把伪造的客户端身份头写入你的 `llm-pi-ai` provider 配置，随每次请求真实发到上游网关—
> L115: - 为任意已配置的 `llm-pi-ai` provider 一键应用/清除/切换伪装：**Claude Code**、**Codex**、或自定义请求头。

## 星数曲线

```mermaid
xychart-beta
    title "ymh0000123/dsh-client-masquerade 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-30"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-01 15 → 2026-12-30 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `354b67e136b7` · [字段定义](../../DATASET.md)*
