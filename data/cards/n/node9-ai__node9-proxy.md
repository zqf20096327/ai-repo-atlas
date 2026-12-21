# node9-ai/node9-proxy

⭐ 231 · TypeScript · Apache-2.0 · 推送 2026-12-20 · [GitHub](https://github.com/node9-ai/node9-proxy) · [官网](https://node9.ai/) · 组织维护

**为 AI agent 工具调用设置访问控制、审批与审计的安全网关**

node9 是 AI agent 访问控制工具，以三种形态提供：GitHub Action 扫描仓库中的 agent 配置风险、CLI 拦截本机 agent 的每次工具调用、团队层面的聚合报告。本地防护将命令解析为 shell AST 后判定允许、阻止或等待人工批准；默认阻止读取 ~/.ssh、~/.aws、.env 与私钥，破坏性 git、无 WHERE 的 SQL、curl|bash 等需审批。可在 hook 中运行以对抗权限被跳过的 agent，支持 MCP 网关、容器沙箱、Python SDK 与可选的团队仪表盘，本地模式离线可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 拦截 agent 的每次工具调用：允许、阻止或待人工批准
- 基于 shell AST 解析命令，防止包装绕过检测
- MCP 网关可包装任意 MCP server 并固定工具定义
- AgentVerdict 开源基准数据与代码公开

## 适用场景

- 防止被入侵的 agent 读取 SSH 密钥和云凭据
- 破坏性操作上线前人工审批
- 团队集中查看所有机器上 agent 行为记录并下发策略

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L2:  Access control for AI agents
> L161: node9 is the gate that stands there. It sits between the agent and every tool it calls, and it
> L198: |**MCP gateway**|wrap any MCP server, authorise each tool, and pin tool definitions so a server cannot change them

## 星数曲线

```mermaid
xychart-beta
    title "node9-ai/node9-proxy 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-28", "2026-12-10", "2026-12-12", "2026-12-15", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 224 --> 232
    line [225, 226, 227, 228, 229, 230, 231, 231]
```

2026-11-22 225 → 2026-12-21 231（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `156d3adfef7f` · [字段定义](../../DATASET.md)*
