# tianyupaipai-cmd/xinchao-dynamic-mind

⭐ 17 · JavaScript · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/tianyupaipai-cmd/xinchao-dynamic-mind) · 个人维护 · 中文 README

**给 AI 伴侣类 Agent 提供可持续自托管的心智状态层**

以独立服务形式运行的动态状态引擎，通过 HTTP API 与远程 MCP 接入各类模型与前端，在对话之外持续维护十二维驱动力、念头池、疲惫、睡眠、梦境余韵与短期窗口状态。核心状态机可离线运行，模型调用、长期记忆、OAuth 与通知均为可选适配器；客户端不能直接提交驱动力数值，只能通过有界语义互动反馈。要求 Node.js 20+，支持 npm 与 Docker 部署，默认绑定回环地址，采用 PolyForm Noncommercial 许可，禁止商用。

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

- 通过远程 Streamable HTTP MCP 与 OAuth 2.1 接入，Claude、Codex、自建前端可共享同一服务端
- 核心状态机可离线运行，模型、长期记忆、OAuth、通知均为可选适配器
- 十二维驱动力带档位与来由记录，含疲惫、睡眠、梦境余韵与清晨冻结
- 原子状态持久化、结构化转换日志与只读容器等安全措施

## 适用场景

- 给聊天型 AI 角色加上跨对话持续的心境与疲惫状态
- 自托管一个多个 Agent、网页、移动端共享的状态服务端
- 在不调用大模型的情况下离线运行并扩展状态规则

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: 心潮是一个独立、可自托管的 AI 动态状态层。它在对话之外持续维护驱动力、念头池、疲惫、睡眠、梦境余韵与短期窗口状态，并通过 HTTP API 或远程 MCP 接入不同模型、设备和前端。
> L86: - 标准远程 Streamable HTTP MCP；
> L89: - 通过自己的中间层访问 HTTP API 的 iOS、Android 或其他设备。

## 星数曲线

```mermaid
xychart-beta
    title "tianyupaipai-cmd/xinchao-dynamic-mind 星数(近 9 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-21", "2026-12-23", "2026-12-27"]
    y-axis "stars" 0 --> 244
    line [222, 223, 11, 12, 13, 15, 16, 17, 17]
```

2026-11-10 222 → 2026-12-27 17（-205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `ca16fce31231` · [字段定义](../../DATASET.md)*
