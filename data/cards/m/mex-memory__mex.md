# mex-memory/mex

⭐ 1,822 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/mex-memory/mex) · [官网](https://mexmemory.com) · 组织维护 · 中文 README

**给工程师及其编码 agent 提供共享项目记忆的 CLI 工具**

MEX 以 CLI 形式安装于代码仓库内，通过 Git 共享团队知识：保存个人笔记或从 PR 评审中提取规则（Deep Analysis），将笔记与文件、符号或脚本绑定并校验其是否仍然成立，过期内容会被扣留或指向当前代码。通过 hooks 在 agent 会话启动、收到提示或调用工具时注入相关指导，并在任务结束前做 Stop 检查以发现遗漏步骤。需要 Node.js >=22.17 与 Claude Code 或 Codex 配合；Deep Analysis 复用用户的 agent 计划额度。0.9 版本尚无 mex share 命令，团队共享需经 mex handoff 提交。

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

- 将笔记绑定到文件/符号/脚本并校验其是否仍成立，过期则扣留（mex check 本地运行不调用模型）
- Deep Analysis 从 PR 评审提取规则并与当前代码核对，支持 dry-run 预览与人工审核
- mex graph 构建代码图，支持 TypeScript/JavaScript/Python/Rust/C#
- 本地仪表盘展示 agent 收到的上下文与规则来源

## 适用场景

- 让 Claude Code/Codex 会话自动获得团队的命令与规范指导
- 从 PR 评审沉淀团队约定并随代码变更自动校验
- 跨文件追踪某函数定义的调用方以评估改动影响

## 场景标签

`知识库管理` `知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Living project memory for coding agents.**
> L59: 3. **Bring it into a session.** Hooks can supply relevant guidance at startup, on a prompt or when the agent uses a
> L161: - **Agent usage.** Deep Analysis uses your Claude Code or Codex plan after approval. It can refresh every 7–14 day

## 星数曲线

```mermaid
xychart-beta
    title "mex-memory/mex 星数(近 20 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 1793 --> 1824
    line [1795, 1797, 1798, 1801, 1807, 1808, 1809, 1811, 1812, 1813, 1816, 1818, 1817, 1818, 1820, 1821, 1822, 1821, 1822, 1822]
```

2026-12-04 1,795 → 2027-01-02 1,822（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `92b290b39981` · [字段定义](../../DATASET.md)*
