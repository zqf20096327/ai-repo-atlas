# claudioemmanuel/squeez

⭐ 270 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/claudioemmanuel/squeez) · 个人维护

**给 AI CLI 编码代理压缩工具输出以节省 token 的 hook 工具**

以 Rust 静态二进制形式安装在七种 agent CLI（Claude Code、Copilot CLI、OpenCode、Gemini CLI、Codex CLI、Pi、Hermes）的 hook 中，在模型读取前压缩命令输出、重复读取、截图与重复结果。机制包括 60+ 程序处理器与 41 条过滤规则、跨调用去重、可逆暂存（squeez_retrieve 取回）、净损拒写与出错时回退为原始输出，并按上下文窗口占用自适应强度。零运行时依赖，Windows 需 Git Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- hook 式压缩，输出可逆：被丢弃内容可经 squeez_retrieve 取回
- 60+ 程序处理器与 41 条过滤规则，跨调用 MinHash 去重
- squeez receipt/export 输出节省 token 与成本统计
- 出错时失败开放（fails open），返回原始输出

## 适用场景

- 日常使用 Claude Code 等 CLI 时降低上下文消耗
- 为团队导出 token 节省指标做成本核算
- 长会话中保持大输出仍保留精确标识符

## 场景标签

 · 领域:AI 编码工具基础设施

## 证据(README 行号)

> L12: **squeez decides what tool output reaches your AI coding agent's context — and shows you what that saved.**
> L14: It sits in the hooks of seven agent CLIs (Claude Code, GitHub Copilot CLI, OpenCode, Gemini CLI, OpenAI Codex CLI, 

## 星数曲线

```mermaid
xychart-beta
    title "claudioemmanuel/squeez 星数(近 15 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-31", "2027-01-01"]
    y-axis "stars" 252 --> 271
    line [253, 254, 256, 257, 258, 261, 260, 263, 265, 266, 265, 268, 269, 270, 270]
```

2026-12-03 253 → 2027-01-01 270（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `d5f97836bf07` · [字段定义](../../DATASET.md)*
