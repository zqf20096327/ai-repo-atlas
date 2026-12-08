# ASCIT31/Dark-Moon

⭐ 1,433 · Python · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/ASCIT31/Dark-Moon) · [官网](https://dark-moon.org/) · 组织维护

**面向自有基础设施的开源自主 AI 渗透测试工具**

DarkMoon 是一个命令行形式的自主 AI 渗透测试工具：指向授权目标后自动执行评估流程，每个发现附带具体命令与原始输出。包含 50 个专项 agent，覆盖 Web、API、云（AWS/Azure/GCP）、Active Directory、Kubernetes、CI/CD 与 AI/LLM 端点（OWASP LLM Top 10，garak 探针），并维护攻击路径图（社区版仅标记为 Possible）。通过 Privacy Gateway 在本地对 IP、主机、凭据做令牌化，支持用本地 LLM 运行。依赖 Docker Compose 与 LLM API key 或本地模型。商业 Pro 版提供 web 仪表盘与自动修复 PR，不在开源版中。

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

- 50 个专项 agent，覆盖 Web/API/云/AD/K8s/CI-CD/AI-LLM 攻击面
- Privacy Gateway 本地令牌化真实 IP、主机与凭据，支持本地 LLM 运行
- 每个发现附带具体命令与原始输出，攻击路径分 Evidence-Backed/Possible 两级
- 通过 MCP 编排 140+ 攻击工具，所有 AI 动作经受控日志化 MCP 接口

## 适用场景

- 对自有授权基础设施执行自主渗透测试并留存证据
- 在 CI/CD 流水线中触发渗透测试并按严重度阻断
- 用本地模型对 AI/LLM 推理端点做 OWASP LLM Top 10 探测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: ### Open-source autonomous AI penetration testing — finds, exploits and qualifies every vulnerability on your own in
> L20: **DarkMoon is autonomous AI penetration testing for your own infrastructure.** Point it at an authorized target and
> L103: |🧠 **50 specialist agents**|One agentic system reasons, plans and dispatches specialist agents across every surfac

## 星数曲线

```mermaid
xychart-beta
    title "ASCIT31/Dark-Moon 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1193 --> 1406
    line [1210, 1211, 1215, 1217, 1228, 1233, 1239, 1247, 1260, 1268, 1274, 1276, 1280, 1288, 1294, 1306, 1312, 1318, 1319, 1322, 1330, 1336, 1364, 1376, 1379, 1389, 1389]
```

2026-11-08 1,210 → 2026-12-08 1,389（+179）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `64c87d849f0c` · [字段定义](../../DATASET.md)*
