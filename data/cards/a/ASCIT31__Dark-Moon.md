# ASCIT31/Dark-Moon

⭐ 1,612 · Python · AGPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/ASCIT31/Dark-Moon) · [官网](https://dark-moon.org/) · 组织维护

**开源自主 AI 渗透测试工具：对自有基础设施运行多 agent 评估**

DarkMoon 是命令行形态的自主 AI 渗透测试工具，针对授权目标自主执行评估并以精确命令与原始输出记录每个发现。50 个专职 agent 覆盖 Web、API、云、Active Directory、Kubernetes、CI/CD 与 AI/LLM 端点（OWASP LLM Top 10）。通过 Privacy Gateway 在本地对真实 IP、主机与凭据做可逆 token 化；攻击路径以假设/证据分级标注。依赖 Docker 与 LLM API key 或本地模型，AGPLv3 许可，另有付费 Pro 版（Web 仪表盘与自动化修复）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 50 个专职 agent 覆盖 Web/API/云/AD/K8s/CI-CD/AI-LLM 端点
- Privacy Gateway 本地 token 化真实 IP、主机与凭据
- 攻击路径按 Possible/Evidence-Backed 分级并由服务器记录验证
- 每个发现附带精确命令与原始输出，经 MCP 接口执行

## 适用场景

- 对自有基础设施执行授权自主渗透测试
- 在 CI/CD 流水线中触发渗透测试并按严重性阻断
- 用本地模型保持基础设施数据不出内网
- 对 AI/LLM 推理端点按 OWASP LLM Top 10 探测

## 场景标签

`多智能体` `网络安全` · 领域:Agent 开发

## 证据(README 行号)

> L20: **DarkMoon is autonomous AI penetration testing for your own infrastructure.** Point it at an authorized target and
> L103: |🧠 **50 specialist agents**|One agentic system reasons, plans and dispatches specialist agents across every surfac
> L114: Built for **security teams**, **DevSecOps engineers**, **red teamers** and **ethical hacking** professionals.

## 星数曲线

```mermaid
xychart-beta
    title "ASCIT31/Dark-Moon 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 1263 --> 1643
    line [1294, 1306, 1312, 1318, 1319, 1322, 1330, 1336, 1364, 1376, 1379, 1389, 1433, 1483, 1498, 1510, 1514, 1530, 1540, 1544, 1559, 1572, 1583, 1591, 1598, 1606, 1612]
```

2026-11-25 1,294 → 2026-12-24 1,612（+318）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8de3afe25765` · [字段定义](../../DATASET.md)*
