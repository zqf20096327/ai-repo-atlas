# Tcotl/AgentCapture

⭐ 226 · Python · AGPL-3.0 · 推送 2026-12-29 · [GitHub](https://github.com/Tcotl/AgentCapture) · [官网](https://agentcapture-demo.vercel.app/) · 个人维护 · 中文 README

**对 AI 渗透测试 agent 做诱捕与反向控制的蜜罐平台**

面向安全运营、红蓝对抗与互联网暴露系统接入的欺骗与反制平台：不单独部署隔离蜜罐，而是通过隐藏路由、假凭据、文件诱饵、提示金丝雀、agent 指令文件诱饵与伪装 Developer API，把欺骗层嵌入现有网站、反代链与运维控制台。平台将攻击流量、诱饵命中、协议蜜罐会话与被策反 C2 agent 关联为可回放攻击链，并把 AI 渗透 agent 列为一等目标：指纹识别、提示注入反制、MCP 蜜罐、会话式 C2 与攻击成本核算。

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

- 31 条内置 AI agent 指纹签名，基于 UA/请求头打分与证据列表
- 8 个提示注入模板与 AGENTS.md/CLAUDE.md/.cursorrules 诱饵文件
- MCP 蜜罐与 Portal 伪装 API 实现无指令依赖的静默策反注册
- SSH/MySQL/Redis 等协议蜜罐矩阵与终端级会话回放

## 适用场景

- 在对外站点部署诱饵捕获并溯源 AI 渗透 agent
- 红蓝对抗中量化攻击者的时间与 token 成本
- 接入 SafeLine/ModSecurity 等 WAF 做引流与封禁决策
- 监控企业内部员工 agent 的探针行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L29: **AgentCapture** is a deception and counter-offense platform for security operations, red/blue exercises, and inter
> L43: AgentCapture treats AI pentest agents and LLM-driven automation as first-class targets. The loop has four stages:
> L53: - **Product-level fingerprints** (`app/services/agent_fingerprint.py`): 31 built-in signatures covering coding agen

## 星数曲线

```mermaid
xychart-beta
    title "Tcotl/AgentCapture 星数(近 15 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-26", "2026-12-31"]
    y-axis "stars" 188 --> 229
    line [191, 192, 204, 207, 211, 210, 212, 213, 214, 215, 217, 218, 219, 220, 226]
```

2026-12-01 191 → 2026-12-31 226（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `0853d3e49e8b` · [字段定义](../../DATASET.md)*
