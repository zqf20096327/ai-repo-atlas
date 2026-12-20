# pbakaus/impeccable

⭐ 128,443 · Rust · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**给 AI 编程助手提供设计审美词汇与审查命令的工具集**

Impeccable 为编码 agent 提供一组设计技能：24 个命令覆盖风格调整（bolder/quieter/polish 等）、设计评审（critique 评分、audit 检查无障碍与性能）和收尾工作（harden/clarify/optimize）。附带一个 slop 检测器：63 条确定性规则识别 AI 生成界面的常见套路（如 Inter 字体滥用、紫蓝渐变），无需 LLM 与 API key，可在 agent 内、CI（GitHub/GitLab SARIF 上传）或 Chrome 扩展中运行。通过 npx 安装，支持 Claude Code、Codex CLI、GitHub Copilot 等 20 种编码工具，另有 git submodule 与手动复制两种安装方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 24 个设计命令：Steer/Review/Finish/Iterate live/Plan 五类
- 63 条确定性 slop 检测规则，无 LLM、无 API key
- 支持 GitHub code scanning 与 GitLab Code Quality 的 CI 集成
- 安装器自动为支持的工具配置 design hook，扫描 agent 编辑的每个 UI 文件

## 适用场景

- 让编码 agent 生成界面时避免千篇一律的 AI 风格
- 在 CI 中对 UI 变更做设计质量门禁
- 对现有页面跑无障碍与可用性审查并按优先级修复
- 在浏览器中选中元素实时迭代设计变体

## 场景标签

`代码审查` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L15: Works with Claude Code, Grok Build, Codex CLI, GitHub Copilot, Devin, Replit Agent, Gemini CLI, OpenCode, Google An
> L31: - **A slop detector.** 63 deterministic rules flag the tells above, plus quality problems like cramped padding and 

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 26 点)"
    x-axis ["2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 112536 --> 129889
    line [113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 123627, 124648, 125119, 125535, 125849, 126215, 126728, 127035, 127683, 128077, 128443]
```

2026-11-21 113,982 → 2026-12-20 128,443（+14,461）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `a07340665244` · [字段定义](../../DATASET.md)*
