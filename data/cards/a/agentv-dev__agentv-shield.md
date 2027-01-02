# agentv-dev/agentv-shield

⭐ 3 · Go · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/agentv-dev/agentv-shield) · [官网](https://agentv-dev.github.io) · 个人维护

**AI 编程 agent 的安全层：记录、告警并暂停危险操作**

面向本地运行的 AI 编码 agent 的监控与防护工具：通过 Claude Code hooks、MCP 代理、agentv run、进程/文件/网络监视等采集层记录每条命令、文件访问、网络请求、LLM 调用与包安装，并归属到具体 agent 会话；内置 37 条 YAML+CEL 检测规则，覆盖密钥外泄、远程代码执行、供应链风险、提示注入等，规则可设为仅告警或 Enforce（暂停等待用户放行）。日志本地加密，数据不出机器；另提供 CLI、托盘应用、VS Code 扩展与自托管团队仪表盘。作者声明 agent 以用户身份运行时可停用本工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一事件模型的四类采集层：hooks、agentv run、进程/文件/网络监视、MCP 代理
- 37 条开箱检测规则，均附带真/假阳性测试
- Watch/Enforce 双模式，危险操作暂停等待 Allow once/Always allow/Stop
- 会话级 token 与费用统计，自托管团队仪表盘与 SIEM 导出

## 适用场景

- 审计 Claude Code/Copilot/Cursor 等 agent 在本机执行过的命令与文件访问
- 拦截 curl | sh、误删目录、密钥外发等危险操作
- 检查 agent 安装的包是否存在幻觉包名或仿冒风险
- 团队统一下发签名规则并查看成员 agent 风险报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L45: |👀 **Sees everything**|Every command, file access, network request, LLM call, MCP tool call and package install, fr
> L50: |🧩 **Works with any agent**|Watches the three things every agent ends up doing (processes, files, network). Claude 
> L53: **37 detection rules** out of the box: secrets access and exfiltration, `curl | sh` and other remote code execution

## 星数曲线

```mermaid
xychart-beta
    title "agentv-dev/agentv-shield 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `323a4fb0e918` · [字段定义](../../DATASET.md)*
