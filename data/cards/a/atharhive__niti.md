# atharhive/niti

⭐ 68 · TypeScript · MIT · 推送 2026-12-19 · [GitHub](https://github.com/atharhive/niti) · 个人维护

**面向印度会计师事务所的本地离线 AI 代理工作台**

基于 Tauri v2 + React 前端与回环 FastAPI sidecar 的桌面应用，将税务文档（Form 16、AIS、银行记录）解析为可审阅的税额草稿计算，并可通过本地视觉模型操作配置好的桌面流程（如 TallyPrime）。模型推理默认走本机 Ollama；金额计算由确定性 Python 完成，关键操作需 CA 审批并记录哈希审计日志。当前文档工具仅限内置合成样本数据，无预编译安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 本地 Ollama 推理 + 确定性 Python 计算 + 人工审批的三层分工机制
- 解析 Form 16、AIS、银行记录并生成 Excel 草稿计算与 .ics 提醒
- 带审批门控的桌面视觉操作流程与哈希链审计日志
- 硬件扫描推荐模型层级并管理文本/视觉模型 VRAM

## 适用场景

- 在事务所本机处理客户税务文档生成草稿计算
- 让代理按配置流程操作 TallyPrime 等桌面软件
- 离线环境下排队审批后的邮件等外发动作

## 场景标签

`文档解析` `GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L21: **Niti is a local AI workbench for Indian CA firms.** It turns tax documents into reviewable draft computations and
> L25: The local model plans and chooses tools. Deterministic Python code computes rupee amounts. The CA reviews drafts an
> L61: The browser UI and Python sidecar are the fastest way to explore the repository. A bundled Sharma synthetic workflo

## 星数曲线

```mermaid
xychart-beta
    title "atharhive/niti 星数(近 9 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-20", "2026-12-23", "2026-12-26", "2026-12-31", "2027-01-02"]
    y-axis "stars" 0 --> 74
    line [3, 61, 63, 64, 65, 66, 67, 68, 68]
```

2026-12-09 3 → 2027-01-02 68（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 mid · 依据 README sha `277e5aa8609d` · [字段定义](../../DATASET.md)*
