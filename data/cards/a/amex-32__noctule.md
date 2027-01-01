# amex-32/noctule

⭐ 22 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/amex-32/noctule) · 个人维护

**本地优先的桌面 OSINT 启动器：调查、实体图与报告，可选本地 AI**

基于 Tkinter（Python 3.12）的桌面 OSINT 启动器，覆盖 Windows/Linux/macOS：用户输入目标（邮箱、用户名、域名等），应用构建并执行外部 OSINT 工具，结果存入本地 SQLite 调查库，含时间线、去重结果、实体关系图与 PDF/HTML/JSON/CSV 报告。数据完全本地，无服务器与遥测；AI 助手与本地 Ollama 默认禁用、需用户开启；被动增强模块部分仅经模拟响应测试，作者仅实测 Windows。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 三栏工具启动器，一键串行运行同类别全部工具并生成 PDF 汇总
- 实体关系图区分事实/可能匹配/假设，关系保留来源、置信度与历史
- 本地搜索栏识别 API 密钥、IBAN、JWT、哈希等模式（pyWhat），不外发数据
- 可选 AI 助手：本地 Ollama 或外部 API（Anthropic/Gemini/OpenAI 兼容），默认关闭

## 适用场景

- 对邮箱、用户名、域名等目标开展结构化 OSINT 调查
- 在离线或隐私敏感环境下用本地模型辅助分析调查数据
- 将多个工具的发现整理为可导出的实体图与正式报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Lanceur OSINT de bureau pour Windows, Linux et macOS : investigations, graphe d'entités, rapports et assistant IA f
> L26: Noctule est une interface Tkinter (Python 3.12) qui rassemble des outils OSINT : on choisit un outil, on saisit uni
> L99: Facultatif et **désactivé par défaut**. Discussion avec sources citées, suggestions de relations à valider avant d'

## 星数曲线

```mermaid
xychart-beta
    title "amex-32/noctule 星数(近 11 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-19", "2026-12-21", "2026-12-23", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 23
    line [8, 11, 13, 14, 15, 16, 18, 20, 21, 22, 22]
```

2026-12-10 8 → 2027-01-01 22（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `0f93bf9dd932` · [字段定义](../../DATASET.md)*
