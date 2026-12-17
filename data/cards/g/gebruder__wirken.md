# gebruder/wirken

⭐ 226 · Rust · MIT · 推送 2026-12-17 · [GitHub](https://github.com/gebruder/wirken) · [官网](https://wirken.ai) · 组织维护

**企业级 agent 网关：隔离通道、托管凭据并审计每次调用**

位于团队消息通道与自主 agent 之间的网关，提供身份管理、按通道隔离、加密凭据保险库与哈希链审计日志。agent 以不可信方处理：凭据不进入模型上下文，shell 命令默认在无网络容器中运行，工具调用按三级权限模型审批，每个动作执行前后均写入可离线验证的审计链。另提供代理模式，为外部 agent 的模型调用与 MCP 工具调用套用同样的门控与记录。以单个静态 Rust 二进制分发，MIT 许可。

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

- 凭据存放于加密保险库，agent 与 LLM 不接触密钥
- 哈希链审计日志支持签名链头与离线校验（wirken audit verify）
- shell 命令默认在无网络的一次性容器中执行
- 支持 Telegram/Discord/Slack/Teams/Matrix 等 10 类通道适配

## 适用场景

- 安全团队为运行中的 agent 建立审批与审计控制
- 给外部编码 agent 发放受限令牌，替代直接持有 provider 密钥
- 通过聊天平台向 agent 委派读文件、调 API 等任务

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Wirken is the enterprise gateway for autonomous agents: the switchboard
> L14: points its model base URL and its MCP client at Wirken and holds a Wirken
> L60:  proxy mode another agent's model calls go through Wirken

## 星数曲线

```mermaid
xychart-beta
    title "gebruder/wirken 星数(近 14 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 214 --> 227
    line [215, 217, 218, 219, 220, 221, 222, 223, 222, 223, 224, 225, 226, 226]
```

2026-11-18 215 → 2026-12-17 226（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `f361626c8313` · [字段定义](../../DATASET.md)*
