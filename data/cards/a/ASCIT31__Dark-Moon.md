# ASCIT31/Dark-Moon

⭐ 1,624 · Python · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/ASCIT31/Dark-Moon) · [官网](https://dark-moon.org/) · 组织维护

**自托管基础设施上的自主 AI 渗透测试 CLI（50 专业 agent）**

ASC-IT（法国图卢兹）开发的开源自主 AI 渗透测试工具：面向授权目标自主执行评估，覆盖 Web、API、云、Active Directory、Kubernetes、CI/CD 与 AI/LLM，50 个专业 agent 协作，每条漏洞附精确命令与原始输出；攻击路径图以假设形式记录、仅在自身记录支持下升级为 Evidence-Backed。支持本地或云端 LLM，Privacy Gateway 在数据发给云模型前替换 IP/主机/凭据为本地 token（识别依赖格式，为降低暴露而非保证）。开源版为 CLI，配合 GitHub/GitLab/Jenkins/VS Code 等集成。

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

- 50 个专业 agent 覆盖 Web/API/云/AD/K8s/CI-CD/AI-LLM
- 每条漏洞附精确命令与原始输出作为证据
- Privacy Gateway 以本地 token 掩码目标标识符
- 攻击路径图区分 Possible 与 Evidence-Backed 状态

## 适用场景

- 对自有基础设施运行自主授权渗透评估
- 本地 LLM 下执行目标数据不出机的渗透测试
- 在 CI/CD 流程中接入自动化安全评估

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L65: **DarkMoon is autonomous AI penetration testing for your own infrastructure.** Point it at an authorized target and
> L9: Darkmoon is an open-source autonomous AI penetration testing tool developed by ASC-IT (Toulouse, France). The Commun
> L120: Supports **cloud providers** (Anthropic, OpenAI, OpenRouter…), **local models** (Ollama, llama.cpp, any OpenAI-com

## 星数曲线

```mermaid
xychart-beta
    title "ASCIT31/Dark-Moon 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 1281 --> 1655
    line [1312, 1318, 1319, 1322, 1330, 1336, 1364, 1376, 1379, 1389, 1433, 1483, 1498, 1510, 1514, 1530, 1540, 1544, 1559, 1572, 1583, 1591, 1598, 1606, 1612, 1614, 1624]
```

2026-11-27 1,312 → 2026-12-26 1,624（+312）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `3ae172cc2dd8` · [字段定义](../../DATASET.md)*
