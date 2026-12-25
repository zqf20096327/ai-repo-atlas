# Tcotl/AgentCapture

⭐ 219 · Python · AGPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/Tcotl/AgentCapture) · [官网](https://agentcapture-demo.vercel.app/) · 组织维护 · 中文 README

**面向红蓝演练的欺骗层蜜罐平台，捕获并反控 AI 渗透 agent**

将欺骗层嵌入已有网站、反向代理与运维控制台的网络安全平台：通过隐藏路由、假凭据、文件诱饵、提示注入模板、agent 指令文件诱饵与 MCP 蜜罐等可独立开关的诱骗面，捕获攻击流量并关联为可回放的攻击链。对 AI 渗透 agent 提供指纹识别（31 条内置签名）、风险引擎、注册招募、任务队列式的持久控制通道，以及攻击成本核算、Playbook 与 SOC/边缘决策 API。基于 Python/FastAPI，支持 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 31 条 AI agent 指纹签名（编码 agent、框架、渗透 agent）与五级风险决策
- 8 种提示注入模板与 MCP 蜜罐（JSON-RPC /mcp，多模板）
- SSH/MySQL/Redis/FTP/SMB/Modbus 等协议蜜罐矩阵与会话回放
- 攻击成本核算：按来源估算 token、交互次数与耗时成本

## 适用场景

- 在面向互联网的系统上线前部署欺骗层并捕获攻击链
- 识别并反制针对内网资产的 AI 渗透 agent 自动化行为
- 红蓝对抗中布置诱饵凭据、假漏洞 API 与横向移动陷阱
- 通过 SOC Bridge 将事件接入既有安全运营流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **AgentCapture** is a deception and counter-offense platform for security operations, red/blue exercises, and inter
> L43: AgentCapture treats AI pentest agents and LLM-driven automation as first-class targets. The loop has four stages:

## 星数曲线

```mermaid
xychart-beta
    title "Tcotl/AgentCapture 星数(近 16 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-25"]
    y-axis "stars" 184 --> 222
    line [187, 189, 191, 192, 204, 207, 211, 210, 212, 213, 214, 215, 217, 218, 219, 219]
```

2026-11-26 187 → 2026-12-25 219（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `890da8b3c67b` · [字段定义](../../DATASET.md)*
