# JiamingShi-JsPhys/chelate-shell

⭐ 13 · Python · MIT · 推送 2026-12-02 · [GitHub](https://github.com/JiamingShi-JsPhys/chelate-shell) · 个人维护

**把本地 agent 技能编排为确定性流水线的插件（25 个技能）**

以单个插件形式分发 25 个科研与工程技能，由 core/router.py 按固定阶段顺序路由，每次调用写入带类型的 gate 结果，首个 FAIL 终止流水线；唯一不可逆步骤（将 process/ 提升到 results/）需要人工针对具体清单签发的批准，密钥存于工作区之外。技能算法在代码中实现（SymPy/pint/RDKit/R/scikit-learn/OpenCV 等，为可选依赖）。面向使用 Claude Code、Codex 等宿主的科研与工程用户，支持聊天命令、注册 subagent 和无头 CLI 三种使用方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 25 个技能按固定阶段顺序确定性路由，同输入产出同计划
- 每次调用写入 GateResult，首个 FAIL 停止流水线并锁定 process/
- 不可逆的提升步骤需人工签发的批准，签名密钥在工作区之外
- 以插件形式安装到 Claude Code、Codex、dsh、CodeBuddy 等宿主

## 适用场景

- 校验公式与单位、审核 DOI 与文献引用一致性
- 检测标注数据集的泄漏与标签错误
- 把图表、报告组装为可编译的 LaTeX 输出
- 在 CI 或脚本中无头运行科研辅助流水线

## 场景标签

`科研工具` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L26: - **The orchestrator does the part a single skill cannot.** `core/router.py` breaks the task down, enforces the fou
> L52: Claude Code, Codex, dsh and CodeBuddy install with a one-line plugin command; Cursor, Windsurf, Cline, Continue, Ro

## 星数曲线

```mermaid
xychart-beta
    title "JiamingShi-JsPhys/chelate-shell 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2027-01-02"]
    y-axis "stars" 10 --> 14
    line [11, 12, 13, 13]
```

2026-12-03 11 → 2027-01-02 13（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `107a43ab1ccd` · [字段定义](../../DATASET.md)*
