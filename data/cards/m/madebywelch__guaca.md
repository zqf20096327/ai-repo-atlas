# madebywelch/guaca

⭐ 60 · Rust · AGPL-3.0 · 推送 2026-11-28 · [GitHub](https://github.com/madebywelch/guaca) · [官网](https://guaca.bot/) · 个人维护

**自托管多智能体群组桌面应用，后台代办只推送要事**

在自有 Mac 或服务器上以容器运行一组 AI agent 的桌面应用：用户提问后 agent 之间互相转交并完成任务，需要用户介入或批量产出时通过应用与手机推送通知。每个 agent 以角色形象显示真实状态（工作/等待/卡住/休眠）；按隔离的 group 组织，通过 MCP server 连接器接入外部服务，开箱支持网页搜索、读取页面与计算器，可另接浏览器或云端计算环境。后端为单主机进程 guacad，桌面端目前支持 macOS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- agent 间互相转交任务的群组协作，异步通知推送至手机
- 每个 agent 以形象面部显示真实运行状态
- 通过 MCP 连接器接入外部服务，支持自选模型提供方，无需账号
- 签名公证的 macOS universal dmg 安装包，附 SHA-256 校验

## 适用场景

- 在自有服务器上挂一组 agent 持续跑任务，合上笔记本也不中断
- 多个 agent 分工处理问题并互相审核，只需看推送结果
- 通过连接器让 agent 访问自有服务与工具

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L7: Guaca is a group of agents you run yourself. You ask one, and they hand work to
> L17: Guaca is free and open source under the AGPL. The agents run in one host,
> L21: the model providers you choose, and no account is needed.

## 星数曲线

```mermaid
xychart-beta
    title "madebywelch/guaca 星数(近 11 点)"
    x-axis ["2026-10-27", "2026-10-29", "2026-10-31", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-14", "2026-11-20", "2026-11-21", "2026-11-29"]
    y-axis "stars" 47 --> 61
    line [49, 52, 54, 55, 48, 54, 57, 58, 59, 60, 60]
```

2026-10-27 49 → 2026-11-29 60（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `0ad3cfd9eb19` · [字段定义](../../DATASET.md)*
