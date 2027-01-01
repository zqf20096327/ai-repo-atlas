# Tcotl/AgentCapture

⭐ 226 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/Tcotl/AgentCapture) · [官网](https://agentcapture-demo.vercel.app/) · 组织维护 · 中文 README

**面向安全运营的欺骗式蜜罐平台，捕获并反向控制 AI 渗透 agent**

将欺骗层嵌入现有网站、反向代理链与运维控制台的蜜罐平台：通过隐藏路由、伪造凭据、文件诱饵、提示词金丝雀与伪装 Developer API 等诱捕面，将攻击流量、凭据投递、API 探测与被招募的 C2 agent 汇聚为可回放的攻击链。将 AI 渗透 agent 与 LLM 自动化作为一类目标，提供 31 条内置指纹识别、8 种提示词注入模板、MCP 蜜罐与对话式 C2；另含攻击成本核算、WAF 适配器、SOC 桥接与协议蜜ypot 矩阵。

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

- 31 条内置签名识别 Claude Code、Codex、LangChain 等编码/渗透 agent
- 8 种可见页面提示词注入模板与 AGENTS.md/CLAUDE.md 指令文件诱饵
- MCP 蜜罐（JSON-RPC /mcp）与 Portal/MCP/主机三平面共享任务队列
- 攻击成本核算：按来源估算 token、交互次数与美元成本

## 适用场景

- 为暴露互联网的系统嵌入欺骗层并捕获攻击链
- 识别并反向控制进入站点的 AI 渗透 agent
- 红蓝对抗演练中部署诱饵与测量攻击者成本
- 将蜜罐事件接入 SafeLine/ModSecurity 等 WAF 与 SOC 流程

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **AgentCapture** is a deception and counter-offense platform for security operations, red/blue exercises, and inter
> L43: AgentCapture treats AI pentest agents and LLM-driven automation as first-class targets. The loop has four stages:

## 星数曲线

```mermaid
xychart-beta
    title "Tcotl/AgentCapture 星数(近 15 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-31", "2027-01-01"]
    y-axis "stars" 189 --> 229
    line [192, 204, 207, 211, 210, 212, 213, 214, 215, 217, 218, 219, 220, 226, 226]
```

2026-12-02 192 → 2027-01-01 226（+34）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8f904b068ea2` · [字段定义](../../DATASET.md)*
