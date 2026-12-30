# PrimeFoldTools/Andon

⭐ 173 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/PrimeFoldTools/Andon) · [官网](https://primefold.tools) · 个人维护

**给 AI 编码 agent 加质量防错钩子，杜绝无证据的完成声明**

借鉴精益生产的开源操作套件：以 Stop/UserPromptSubmit/PreToolUse 三类钩子拦截 AI 编码 agent 的典型失误——无验证记录的 "done" 声明、会话开始丢失上下文、隐藏退出状态的管道命令。核心机制是把反复出现的缺陷记录为“缺陷→根因→防错措施→结果”条目，并以测试套件强制复查控制措施。以 Claude Code / Codex 插件安装，或手动复制模板与脚本；脚本仅依赖 Python 标准库。钩子默认 warn 模式，block 模式需自行验证后启用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claim-check Stop 钩子检测完成声明并核对验证记录（warn/block 模式）
- pipe-guard 钩子拦截隐藏退出状态的测试命令（默认关闭）
- MEMORY.md 结构化记忆文件 + 自动在会话开始读取
- Defect Ledger 记录真实缺陷并对失效控制强制失败测试

## 适用场景

- 让 Claude Code/Codex 不再无验证就声称任务完成
- 跨会话保留项目决策与规则，避免 agent 重复犯错
- 并行多会话时防止文件冲突与上下文漂移

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A Lean *quality system* for AI-assisted work — operators turn recurring defects into countermeasures. Built by a man
> L60: The claim-check hook detects some completion phrases and checks their verification entries. In block mode, a failed
> L81: ## Install as a Claude Code plugin

## 星数曲线

```mermaid
xychart-beta
    title "PrimeFoldTools/Andon 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-30"]
    y-axis "stars" 169 --> 174
    line [170, 171, 172, 173, 173]
```

2026-12-01 170 → 2026-12-30 173（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `caee2778740e` · [字段定义](../../DATASET.md)*
