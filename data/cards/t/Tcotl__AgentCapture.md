# Tcotl/AgentCapture

⭐ 191 · Python · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/Tcotl/AgentCapture) · [官网](https://agentcapture-demo.vercel.app/) · 个人维护 · 中文 README

**面向安全团队的反向控制 AI 渗透 agent 的欺骗层蜜罐平台**

AgentCapture 是一个蜜罐态势感知与反制平台，以欺骗层形式嵌入现有网站、反向代理链与运维控制台，通过隐藏路由、假凭据、文件诱饵、JSONP 探测与浏览器遥测识别自动化扫描与 AI agent 探测。其核心机制包括：SSH/MySQL/Redis 等协议蜜罐矩阵、三类诱饵闭环绑定、内网线索构成的 honeynet 链路，以及针对 30+ 主流 agent 的指纹识别、MCP 蜜罐与对话式 C2 控制台。README 称 13 个真实部署的 agent 全部被捕获并注册。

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

- SSH/MySQL/Redis/FTP/ElasticSearch 协议蜜罐矩阵与统一凭据管道
- AI-agent 指纹识别（30+ 主流 agent）与 AGENTS.md/CLAUDE.md 指令文件诱饵、MCP 蜜罐
- 会话水印诱饵凭据实现横向复用溯源（lateral_credential_reuse 告警）
- 对话式 C2 控制台与 JSONP/回声/下载/登录联合取证链

## 适用场景

- 为互联网系统添加非侵入式欺骗层并监控攻击流量
- 红蓝对抗中识别并反制 AI 渗透测试 agent
- 通过水印凭据追踪凭据泄露路径与横向移动

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L31: AgentCapture is a honeypot situational-awareness and counter-offensive platform for security monitoring, red/blue t
> L53: - **AI-agent fingerprinting & counter-measures**: product-level fingerprints for 23 mainstream agents with confiden

## 星数曲线

```mermaid
xychart-beta
    title "Tcotl/AgentCapture 星数(近 20 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-29"]
    y-axis "stars" 142 --> 195
    line [149, 150, 153, 158, 159, 161, 146, 172, 173, 176, 177, 179, 181, 182, 184, 185, 187, 189, 191, 191]
```

2026-10-27 149 → 2026-11-29 191（+42）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 low · 依据 README sha `77bde35af22d` · [字段定义](../../DATASET.md)*
