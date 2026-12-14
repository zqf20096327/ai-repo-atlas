# pbakaus/impeccable

⭐ 125,849 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/pbakaus/impeccable) · [官网](https://impeccable.style) · 个人维护

**给编码 agent 用的设计词汇与命令集，检测并修正 AI 风格化设计**

以 skill 形式安装到 Claude Code、Codex CLI、GitHub Copilot 等编码工具中的设计工具集：提供 24 条 /impeccable 命令（bolder、critique、audit、polish 等），覆盖设计方向、UX 评审与技术审计。核心机制包括 63 条确定性 slop 检测规则（无需 LLM 与 API key）、每次编辑触发的 design hook、CI/终端的 detect CLI（支持 SARIF 上传 GitHub code scanning）、Chrome 扩展可视化叠加，以及操作浏览器元素的 live 模式。通过 npx 安装，或 git submodule、手动复制部署；Node 仅 npx 需要，检测引擎为自带二进制。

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

- 24 条斜杠命令覆盖设计、评审、收尾、迭代、规划五类
- 63 条确定性检测规则，无 LLM、无 API key
- detect CLI 支持 URL 扫描与 SARIF/GitHub code scanning 集成
- design hook 在 agent 编辑 UI 文件时自动返回检测结果

## 适用场景

- 让编码 agent 生成的页面符合团队视觉体系
- 在 CI 中对前端页面做可访问性与设计回归检查
- 在浏览器中选取元素并迭代多个样式变体

## 场景标签

 · 领域:开发工具/设计质量

## 证据(README 行号)

> L3: The bar for what you ship when you build with AI agents. Inside your agent, Impeccable removes slop, improves what's
> L11: It installs the skills for your coding tools. No account needed.
> L31: - **A slop detector.** 63 deterministic rules flag the tells above, plus quality problems like cramped padding and 

## 星数曲线

```mermaid
xychart-beta
    title "pbakaus/impeccable 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 109131 --> 127368
    line [110650, 111352, 112119, 112846, 113404, 113982, 114466, 114949, 115636, 116854, 117495, 118014, 118455, 118933, 119706, 120636, 121376, 122024, 122481, 122973, 123627, 124648, 125119, 125535, 125849]
```

2026-11-15 110,650 → 2026-12-14 125,849（+15,199）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `50e1d4df9599` · [字段定义](../../DATASET.md)*
