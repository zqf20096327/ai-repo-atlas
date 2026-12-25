# jamese345/full-ai-soc-platform

⭐ 3 · Python · MIT · 推送 2026-11-12 · [GitHub](https://github.com/jamese345/full-ai-soc-platform) · 个人维护

**AI 驱动的端到端安全运营（SOC）平台：告警检测到报告**

用 Python 构建的一体化安全运营流水线，覆盖告警摄入、规则与机器学习异常检测、风险评分与分诊、IOC 提取与威胁情报富化、MITRE ATT&CK 映射（内置约 867 条攻击模式数据集）、基于 RAG 的调查知识层、调查 Agent、SQLite 持久化的案件管理、JSON 结构化报告，以及 Streamlit 仪表盘。AI 调查层仅在证据范围内输出，LLM 不可用时回退到确定性 SOC 分析。附带 148 个自动化测试。安装需克隆仓库、pip 装依赖并配置 API 密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则+Scikit-learn 机器学习的异常检测与风险分诊流水线
- RAG 调查知识层（调查方法论、钓鱼、暴力破解等）支撑 AI 调查
- LLM 失败时安全回退到确定性 SOC 证据分析
- 148 个自动化测试覆盖主要组件

## 适用场景

- 模拟或搭建端到端 SOC 工作流：从告警到案件与报告
- 对安全告警做 MITRE ATT&CK 技术映射与情报富化
- 用 AI 辅助调查但要求输出可溯源、不虚构事实

## 场景标签

`网络安全` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: An end-to-end **AI-powered Security Operations Center (SOC) platform** built with Python, machine learning, threat i
> L86: If the LLM is unavailable or fails, the platform safely falls back to the underlying SOC evidence instead of treati
> L286: python main.py

## 星数曲线

```mermaid
xychart-beta
    title "jamese345/full-ai-soc-platform 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ba3d7164a16c` · [字段定义](../../DATASET.md)*
