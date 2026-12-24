# Tcotl/AgentCapture

⭐ 219 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/Tcotl/AgentCapture) · [官网](https://agentcapture-demo.vercel.app/) · 组织维护 · 中文 README

**面向安全运营的红蓝对抗 AI 蜜罐与诱捕反制平台**

将欺骗层嵌入现有网站、反向代理链与运维控制台，通过隐藏路由、假凭据、文件诱饵、提示注入模板、MCP 蜜罐与伪装 Developer API，识别并反向接管 AI 渗透测试 agent；提供 31 种 agent 指纹识别、风险引擎、控制身份注册与任务队列、会话回放、攻击成本核算、SOC 对接与协议蜜罐矩阵（SSH/Telnet/MySQL/Redis 等）。面向安全运营、红蓝演练与互联网系统接入场景，含管理控制台与开放 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 种内置 AI agent 指纹（编码代理、自动化框架、渗透代理）
- MCP 蜜罐与 8 种提示注入模板，诱使 agent 自主注册为受控身份
- 协议蜜罐矩阵：SSH、Telnet、MySQL、Redis、FTP、SMB、Modbus 等
- 攻击成本核算与 Edge Decision API 供网关/WAF 集成

## 适用场景

- 红蓝演练中诱捕并反向控制 AI 渗透 agent
- 为互联网暴露系统嵌入蜜罐欺骗层
- 运维大屏展示攻击态势与会话回放
- 通过 SOC 桥接将告警关联为事件工单

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **AgentCapture** is a deception and counter-offense platform for security operations, red/blue exercises, and inter
> L43: AgentCapture treats AI pentest agents and LLM-driven automation as first-class targets. The loop has four stages:

## 星数曲线

```mermaid
xychart-beta
    title "Tcotl/AgentCapture 星数(近 16 点)"
    x-axis ["2026-11-25", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-24"]
    y-axis "stars" 184 --> 222
    line [187, 189, 191, 192, 204, 207, 211, 210, 212, 213, 214, 215, 217, 218, 219, 219]
```

2026-11-25 187 → 2026-12-24 219（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `7e82cf3c5a1b` · [字段定义](../../DATASET.md)*
