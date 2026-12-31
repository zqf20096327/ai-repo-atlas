# tianyupaipai-cmd/xinchao-dynamic-mind

⭐ 18 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/tianyupaipai-cmd/xinchao-dynamic-mind) · 个人维护 · 中文 README

**给 AI 伴聊角色维护驱动力、念头与睡眠等动态状态的自托管引擎**

心潮是一个独立、可自托管的 AI 动态状态层，在对话之外持续维护驱动力、念头池、疲惫、睡眠、梦境余韵与短期窗口状态，通过 HTTP API 或远程 MCP 供不同模型、设备和前端接入。核心状态机可离线运行，模型、长期记忆、OAuth 和通知均为可选适配器；README 明确说明模拟可解释的动态状态而不宣称产生意识。以 Node.js 服务形式部署，提供 Docker Compose 路径，许可为 PolyForm Noncommercial，禁止商业用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 十二维驱动力、念头池、疲惫/睡眠/梦境余韵的状态机，可离线运行
- 通过远程 Streamable HTTP MCP、OAuth 2.1 MCP 或 HTTP API 接入多终端
- 服务端不绑定特定模型，Claude、Codex、自建前端可共享同一服务端
- 原子状态持久化、结构化转换日志与隐私审计（只记录摘要与交付元数据）

## 适用场景

- 给陪伴型 AI 角色加上随时间演变的驱动力和情绪状态
- 让 AI 跨会话窗口维持对用户的短期状态连续性
- 自托管部署多终端共享的 MCP 状态服务
- 为自建聊天前端接入动态状态与疲惫/睡眠节律

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 心潮是一个独立、可自托管的 AI 动态状态层。它在对话之外持续维护驱动力、念头池、疲惫、睡眠、梦境余韵与短期窗口状态，并通过 HTTP API 或远程 MCP 接入不同模型、设备和前端。
> L88: - 标准远程 Streamable HTTP MCP；
> L93: 心潮不绑定 Claude。Claude、Codex、其他 Agent、自建网页和移动应用可以共享同一个服务端，但每条 MCP 连接会获得独立窗口会话。

## 星数曲线

```mermaid
xychart-beta
    title "tianyupaipai-cmd/xinchao-dynamic-mind 星数(近 8 点)"
    x-axis ["2026-11-13", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-23", "2026-12-31"]
    y-axis "stars" 0 --> 244
    line [223, 11, 12, 13, 15, 16, 17, 18]
```

2026-11-13 223 → 2026-12-31 18（-205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `26e1d7bdd584` · [字段定义](../../DATASET.md)*
