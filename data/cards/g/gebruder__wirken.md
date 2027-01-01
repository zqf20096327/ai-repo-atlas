# gebruder/wirken

⭐ 226 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 组织维护

**给企业安全团队管理自治 agent 的网关**

Rust 编写的单静态二进制网关，位于团队消息渠道与 AI agent 之间：每个渠道独立进程隔离，凭证存于加密 vault 且模型不可见，工具调用写入哈希链审计日志，shell 命令默认在无网络容器沙箱执行，三层权限模型加操作员审批。也以代理模式托管外部 agent 的模型与 MCP 调用。预装二进制覆盖 Linux/macOS/Windows，沙箱功能依赖 Docker，Linux 渠道适配器需 kernel 6.2 与 Landlock。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 凭证永不进入模型上下文：加密 vault 在边缘注入
- 哈希链审计日志，每条工具调用含触发者签名链头
- 默认无网络容器沙箱，egress 支持白名单代理路由
- 单静态 Rust 二进制，可在隔离/气隙环境运行

## 适用场景

- 安全团队为 agent 行为建立可审计的执行门控
- 把多个聊天渠道接入受控 agent 执行环境
- 为不由自己运行的编码 agent 或脚本代理模型与 MCP 调用

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L11: It also stands in front of agents it does not run. A coding agent or a script
> L44: - **Every action is logged and attributed.** Each tool call is written to a

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 220 --> 228
    line [221, 222, 223, 222, 223, 224, 225, 226, 227, 226, 226]
```

2026-12-03 221 → 2027-01-01 226（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `59f031f9dcea` · [字段定义](../../DATASET.md)*
