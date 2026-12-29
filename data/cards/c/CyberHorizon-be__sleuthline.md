# CyberHorizon-be/sleuthline

⭐ 15 · Python · MIT · 推送 2026-11-18 · [GitHub](https://github.com/CyberHorizon-be/sleuthline) · [官网](https://cyberhorizon.be/) · 组织维护

**给 DFIR 分析师的 Windows 取证流水线：LLM 代理产出带证据引用的事件响应报告**

在隔离 Windows VM 上运行的 DFIR 流水线：读取 KAPE 磁盘收集、内存镜像与网络抓包，用 Volatility 3、Suricata、EZTools、Hayabusa 等取证工具解析，归一化到单一 DuckDB UTC 时间线，随后由 LLM 代理按 playbook 逐步调查并生成 Word 报告，每条结论引用数据库中可验证记录。要求管理员 PowerShell、隔离 VM 与约 100 GB 空间；README 强调报告须经合格分析师审核，不构成自动化专家。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 四步命令流水线：inventory→parse→normalize→analyze，输出 DuckDB 时间线
- 每条报告结论可溯源到 <output>#<record> 与原始文件路径
- 支持磁盘、内存、网络三类来源的独立证据交叉验证
- LLM 后端可选 Claude、OpenAI 兼容 API 或本地模型（Ollama/LM Studio/vLLM）

## 适用场景

- 从 KAPE 三合一生成带证据引用的事件响应报告
- 仅用内存镜像调查主机入侵（进程注入、C2）
- 用 Suricata 警报分析 pcab 抓包中的爆破与外联行为
- 离线 VM 中用本地模型避免数据出网

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L9: **A DFIR evidence platform with an AI investigation layer: from a KAPE collection, a memory image and network captur
> L11: Sleuthline is a Windows DFIR pipeline for an isolated analysis VM. It takes a KAPE triage collection (e.g. `!SANS_T
> L23: - **Any model.** Claude (default), any OpenAI-compatible API, or a local model (Ollama, LM Studio, vLLM) so that no

## 星数曲线

```mermaid
xychart-beta
    title "CyberHorizon-be/sleuthline 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `9dc4704175ad` · [字段定义](../../DATASET.md)*
