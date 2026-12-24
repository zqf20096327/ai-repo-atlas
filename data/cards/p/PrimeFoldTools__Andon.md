# PrimeFoldTools/Andon

⭐ 173 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/PrimeFoldTools/Andon) · [官网](https://primefold.tools) · 个人维护

**给 AI 编码代理加装防伪'done'钩子的精益质量工具包**

由制造业操作员构建的精益质量系统，以 Claude Code/Codex 插件形式提供 Stop/UserPromptSubmit/PreToolUse 三类钩子：claim-check 钩子检测完成声明并核对同会话验证记录，pipe-guard 钩子拦截会掩盖退出状态的管道命令，auto-orient 钩子会话开始时读取 memory/MEMORY.md。配套缺陷台账（defect→根因→对策→结果）与五名 agent 简报。核心脚本仅用 Python 标准库，无依赖；README 自述验证匹配为词元重叠、不构成真实证明。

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

- claim-check 钩子拦截无验证记录的"done"声明（warn/block 模式）
- pipe-guard 钩子拦截 pytest|tail 等掩盖退出码的命令
- 四层结构：memory 文件→CLAUDE.md→钩子→agent 团队，逐层可选
- 缺陷台账带 verdict 与复查日期，逾期未复查控制项即测试失败

## 适用场景

- 让 Claude Code/Codex 声称完成前必须留下验证记录
- 为多会话并行开发建立共享记忆与防漂移机制
- 把反复出现的 AI 错误固化为钩子/测试类对策

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A Lean *quality system* for AI-assisted work — operators turn recurring defects into countermeasures. Built by a man
> L90: - **Hooks, on at once:** the claim-check Stop hook in **warn** mode, the auto-orient UserPromptSubmit hook (it read
> L126: |Claude Code|plugin (above)|yes|

## 星数曲线

```mermaid
xychart-beta
    title "PrimeFoldTools/Andon 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-12-02", "2026-12-03", "2026-12-12", "2026-12-24"]
    y-axis "stars" 169 --> 174
    line [170, 171, 172, 173, 173]
```

2026-11-25 170 → 2026-12-24 173（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `8e73a8ea92a4` · [字段定义](../../DATASET.md)*
