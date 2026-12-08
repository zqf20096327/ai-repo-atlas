# Tcotl/AgentCapture

⭐ 212 · Python · AGPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/Tcotl/AgentCapture) · [官网](https://agentcapture-demo.vercel.app/) · 组织维护 · 中文 README

**面向 AI 渗透 agent 的欺骗层蜜罐与反制平台**

以欺骗层形式嵌入现有网站、反向代理链与运维控制台的蜜罐态势感知与反制平台：通过隐藏路由、伪造凭据、文件诱饵、JSONP 探测与浏览器遥测识别自动化扫描与 AI agent 探测。针对 AI agent 提供 23-30+ 主流 agent 的产品级指纹识别、指令文件诱饵（AGENTS.md/CLAUDE.md）、MCP 蜜罐工具服务、会话金丝雀令牌归因，以及对话式 C2 控制台下发自然语言任务。附带 SSH/Telnet/MySQL 等协议蜜罐矩阵与蜜网联动，Docker Compose 一键部署，无需改动业务代码。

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

- 产品级指纹识别 23+ 主流 AI agent 并带置信度与证据链
- MCP 蜜罐与指令文件诱饵（AGENTS.md/CLAUDE.md/.cursorrules）捕获自动读取指令的 agent
- 对话式 C2 控制台：自然语言指令、9 种操作原语、任务审批与租约
- SSH 假文件系统植入内网线索构成蜜网，跨面凭据复用自动告警

## 适用场景

- 安全团队监测针对 Web 系统的自动化与 AI agent 探测
- 红蓝对抗中部署欺骗层收集攻击链证据
- 识别并追踪凭据泄露与横向移动行为

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: AgentCapture is a honeypot situational-awareness and counter-offensive platform for security monitoring, red/blue t
> L53: - **AI-agent fingerprinting & counter-measures**: product-level fingerprints for 23 mainstream agents with confiden

## 星数曲线

```mermaid
xychart-beta
    title "Tcotl/AgentCapture 星数(近 18 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 169 --> 214
    line [172, 173, 176, 177, 179, 181, 182, 184, 185, 187, 189, 191, 192, 204, 207, 211, 210, 210]
```

2026-11-08 172 → 2026-12-08 210（+38）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 low · 依据 README sha `01bfd333f661` · [字段定义](../../DATASET.md)*
