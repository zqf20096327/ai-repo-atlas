# systasys/skeptopus

⭐ 3 · JavaScript · MIT · 推送 2026-12-11 · [GitHub](https://github.com/systasys/skeptopus) · [官网](https://skeptopus.systasys.com/) · 组织维护

**给 AI 编码代理的声明做本地核验的检查工具**

SkeptOpus 是一个本地运行的验证工具：读取 AI 编码代理给出的总结声明（提交、推送、合并、测试、文件、评论、部署），逐条对照可观测证据并给出 SEEN/NOT FOUND/CONTRADICTED/COULDN'T LOOK 四种判定。通过 npx 安装后可挂钩 Claude Code、Codex、Cursor、Gemini CLI 等工具，也提供 MCP 服务器供代理自查，另有 GitHub Actions 工作流在 PR 上留验证回执。MIT 许可，无服务器、无账号、无遥测，数据保留在本地。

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

- 对 AI 声明逐条核验并给出 SEEN/NOT FOUND/CONTRADICTED/COULDN'T LOOK 四种判定
- npx 一条命令挂钩检测到的 AI 编码工具，并保留原配置备份
- 提供 MCP 服务器（stdin/stdout），供 AI 在发言前自查
- GitHub Actions 工作流在 PR 上输出验证回执，支持 md/junit 输出格式

## 适用场景

- 核验 AI 编码代理声称的提交、推送、测试是否属实
- 在 CI 中核验 AI 写的 pull request 并留回执
- 用 MCP 让 AI 在发言前自查声明
- 本地隐私敏感环境下做代理行为审计

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L4:  A small checker that runs on your machine and verifies what AI coding agents claim:
> L15: An agent ends its turn with a confident summary. SkeptOpus reads it, finds each claim, and goes to look for itself:
> L51: npx skeptopus install             # hooks every AI coding tool it finds
> L72: The hook checks what the AI said, after it said it. The MCP server lets the AI check before it speaks. `npx skeptop

## 星数曲线

```mermaid
xychart-beta
    title "systasys/skeptopus 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-13"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-13 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `814d6e5bf3ab` · [字段定义](../../DATASET.md)*
