# 0v3r51ght/agsot

⭐ 3 · JavaScript · CC-BY-4.0 · 推送 2026-12-29 · [GitHub](https://github.com/0v3r51ght/agsot) · 个人维护

**渗透测试/红队人员的 agentic 攻防安全终端工具集**

一个运行于终端的 agentic 攻击性安全 harness：从单一终端完成规划、侦察、利用、验证与防守，运行真实工具（内置 nmap/masscan/sqlmap/gobuster/dirb 侦察包与 HexStrike AI 150+ 工具）、持久化证据存储、 specialist 派遣与自验证。机制上按六个 platoon（战术/侦察/特勤/黑行动/监督/堡垒）路由 agent，操作回合强制经 `agsot_platoons` 注册表派遣后方可解锁工具。面向授权范围内的渗透测试、红队、安全研究与 CTF 用户。安装器支持 Linux/macOS，需 Node.js 20+ 与至少一个 provider 的 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | CC-BY-4.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个 platoon 单元按 Tactical→Scout→SpecOps→BlackOps→Oversight→Citadel 流程路由 agent
- 操作回合的运行时门控：先读 platoon 注册表并成功派遣才解锁 bash/MCP 等工具
- 支持任意 OpenAI 兼容自定义端点，经 /v1/models 动态发现模型并标注 FREE/PAID
- 自带 HexStrike AI 与免改系统包的预装侦察工具集

## 适用场景

- 为授权的渗透测试项目做规划、侦察与利用验证
- 红队行动中派遣专业化 agent 执行凭据访问、横向移动等任务
- CTF 与自有权系统的安全评估
- 对 agent 报告的发现做证据与幻觉校验

## 场景标签

`网络安全` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L5: **An agentic offensive-security harness. Plan, recon, exploit, verify, and defend from one terminal.**
> L35: Platoons are how A.G.S.O.T organizes agents, skills, tools, and MCP servers. The model is the commander: when the u
> L145: Custom providers are discovered dynamically. A.G.S.O.T calls the provider's `/v1/models` endpoint with the configu

## 星数曲线

```mermaid
xychart-beta
    title "0v3r51ght/agsot 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-30 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `432ab22ff0d4` · [字段定义](../../DATASET.md)*
