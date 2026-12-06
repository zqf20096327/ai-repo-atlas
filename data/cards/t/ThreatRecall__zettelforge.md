# ThreatRecall/zettelforge

⭐ 70 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/ThreatRecall/zettelforge) · [官网](https://docs.threatrecall.ai/) · 组织维护

**面向 CTI 分析团队的 agentic 记忆系统：STIX 知识图谱+离线 RAG**

以 Python 库形式提供的威胁情报记忆系统：从分析笔记与威胁报告中提取 CVE、威胁行为者、IOC 与 ATT&CK 技术，解析行为者别名，构建 STIX 2.1 知识图谱（SQLite+LanceDB 存储），通过向量检索与图遍历的混合检索回溯历史调查。嵌入用 fastembed（ONNX）在进程内运行，默认连接本机 Ollama，无需 API key，模型预载后可完全离线。通过 MCP server 向 Claude Code 暴露 7 个工具，另提供 CrewAI 集成 extra；商业发行版 ThreatRecall 提供 TypeDB 后端、OpenCTI 同步与多租户认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- STIX 2.1 知识图谱与威胁行为者别名解析（APT28=Fancy Bear）
- 向量相似度+图遍历的混合检索，按 5 种意图类型加权
- 进程内运行：fastembed 嵌入，无需 API key，模型预载后可离线
- MCP server 暴露 7 个工具，供 Claude Code 调用

## 适用场景

- 为 SOC 团队保存并检索历史调查上下文
- 把 Sigma/YARA 检测规则作为记忆原语入库并关联 ATT&CK 技术
- 让 Claude Code 通过 MCP 查询团队积累的威胁情报记忆

## 场景标签

`知识图谱` `RAG` `网络安全` · 领域:知识与检索

## 证据(README 行号)

> L7: It extracts CVEs, threat actors, IOCs, and ATT&CK techniques from analyst notes and threat reports, resolves aliases
> L39: ZettelForge was built for analysts who think in threat graphs. It extracts CVEs, threat actors, IOCs, and ATT&CK te

## 星数曲线

```mermaid
xychart-beta
    title "ThreatRecall/zettelforge 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-11", "2026-11-15", "2026-11-20", "2026-11-25", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 65 --> 71
    line [66, 67, 68, 67, 68, 69, 70, 70]
```

2026-11-06 66 → 2026-12-06 70（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `3a9e3e5c5546` · [字段定义](../../DATASET.md)*
