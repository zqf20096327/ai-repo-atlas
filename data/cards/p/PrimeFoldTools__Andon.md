# PrimeFoldTools/Andon

⭐ 173 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/PrimeFoldTools/Andon) · [官网](https://primefold.tools) · 个人维护

**给 AI 编码 agent 加质检钩子，防止无凭据宣称“完成”**

借鉴丰田 Andon 与精益生产的 AI 辅助开发质控工具包：以 Stop/UserPromptSubmit/PreToolUse 三类钩子拦截虚假的 "done" 宣称，要求 agent 写入验证条目；配合 MEMORY.md 记忆文件、Mistakes 日志与缺陷台账（defect→根因→对策→结果，含复核到期检查），把重复缺陷转为机械化反制（poka-yoke）。分四层渐进采用，Layer 1 无需代码。以 Markdown + 仅用标准库的 Python 脚本提供，可作为 Claude Code / Codex 插件安装。作者声明为个人开源项目，与 Andon Labs 无关联。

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

- claim-check 钩子检测完成类宣称并核对验证条目，支持 warn/block 模式
- pipe-guard 钩子拦截会掩盖退出状态的测试命令（如 pytest | tail、npm test || true）
- 缺陷台账：每条缺陷附验证结论与带复核日期的控制状态，逾期未复核将导致测试套件失败
- 四层结构（记忆/指令/钩子/操作员系统），Layer 1 仅需复制模板文件

## 适用场景

- 防止 AI 编码 agent 在未验证的情况下宣称任务完成
- 让 agent 跨会话保留项目决策与上下文，避免重复解释
- 把反复出现的 AI 失误转化为钩子或测试级别的永久对策
- 在 Claude Code/Codex 之外的 Cursor、Cline 等工具中手动套用模板

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: A Lean *quality system* for AI-assisted work — operators turn recurring defects into countermeasures. Built by a man
> L60: The claim-check hook detects some completion phrases and checks their verification entries. In block mode, a failed
> L130: |Open models|run Claude Code or Codex against a local model|the same as that app|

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `856164664291` · [字段定义](../../DATASET.md)*
