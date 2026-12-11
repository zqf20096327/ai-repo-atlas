# ASCIT31/Dark-Moon

⭐ 1,483 · Python · AGPL-3.0 · 推送 2026-12-08 · [GitHub](https://github.com/ASCIT31/Dark-Moon) · [官网](https://dark-moon.org/) · 组织维护

**在本地模型上运行的自主 AI 渗透测试工具：对自有基础设施执行渗透测试并留下证据**

开源（AGPLv3）的自主 AI 渗透测试 CLI 工具：授权目标后由 50 个专业 Agent 的系统自主执行评估，每个发现附带精确命令与原始输出。攻击路径图由 Agent 声明，服务器按自身记录标记为 Evidence-Backed 或 Possible（社区版仅有 Possible）。通过隐私网关对 IP、主机名、凭据进行本地 tokenization，模型仅在占位符上进行推理；所有命令通过日志化的 MCP 接口执行，覆盖 Web、API、云、AD、Kubernetes、CI/CD 及 LLM 端点（基于 garak 的 OWASP LLM Top 10）。需要 Docker Compose 和 LLM API key 或本地模型。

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

- 50 个专业 Agent 覆盖 Web、API、云、AD、Kubernetes、CI/CD、AI/LLM 端点
- Privacy Gateway 本地 tokenization，真实值不出本机
- 140+ 攻击工具经 MCP 编排，AI 不直接执行命令
- 支持本地 LLM（Ollama、llama.cpp）与 OpenAI 兼容 URL

## 适用场景

- 对授权的自有基础设施运行全流程渗透测试
- 在 CI/CD 管道中触发渗透测试并按严重程度失败构建
- 用本地模型做渗透测试以保持数据不出内网
- 对自家 LLM 推理端点做 OWASP LLM Top 10 探测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L20: **DarkMoon is autonomous AI penetration testing for your own infrastructure.** Point it at an authorized target and
> L24: - 🔒 **Runs on a local LLM + Privacy Gateway.** The gateway tokenizes your real IPs, hosts and credentials locally, 
> L103: |🧠 **50 specialist agents**|One agentic system reasons, plans and dispatches specialist agents across every surfac

## 星数曲线

```mermaid
xychart-beta
    title "ASCIT31/Dark-Moon 星数(近 26 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 1191 --> 1509
    line [1217, 1228, 1233, 1239, 1247, 1260, 1268, 1274, 1276, 1280, 1288, 1294, 1306, 1312, 1318, 1319, 1322, 1330, 1336, 1364, 1376, 1379, 1389, 1433, 1483, 1483]
```

2026-11-12 1,217 → 2026-12-11 1,483（+266）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `fa82192c3902` · [字段定义](../../DATASET.md)*
