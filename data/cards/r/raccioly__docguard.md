# raccioly/docguard

⭐ 34 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/raccioly/docguard) · [官网](https://www.npmjs.com/package/docguard-cli) · 个人维护

**AI 辅助开发中文档漂移检测与规范校验 CLI**

面向规范驱动开发（CDD）的文档强制层 CLI：以文档为唯一事实源，将文档声明与代码比对，检测漂移并按 mechanical/agent 两类标注修复方式——机械性修复由 `fix --write` 自动完成，需判断的重写以提示词交给编码 agent。提供 28 个命令、CDD 完整度评分、evidence 声明校验，分发形式覆盖 npm/PyPI/Docker（MCP server）/GitHub Action/Homebrew，并作为 GitHub Spec Kit 社区扩展集成。MIT 许可，核心为 Node.js 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- diagnose→agent 修复→guard 校验的 AI 循环，每条失败转为修复提示词
- 机械漂移由 fix --write 确定性自动修复，无需 AI
- MCP server 只读运行于 Docker 容器，stdio 传输
- Spec Kit 扩展：校验 spec.md/plan.md/tasks.md 的结构与 ID 追溯

## 适用场景

- CI 中拦截文档与代码不一致的合并
- 让编码 agent 按 diagnose 输出的提示词自动修文档
- Spec Kit 项目中逐步校验规格与任务文档质量

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: > **The enforcement layer for Spec-Driven Development.**
> L38: DocGuard enforces **Canonical-Driven Development (CDD)**. In CDD, the documentation is the source of truth, not an 
> L130: - **MCP** (Claude, Cursor, any MCP client) — `claude mcp add docguard -- npx -y docguard-cli mcp`; read-only tools

## 星数曲线

```mermaid
xychart-beta
    title "raccioly/docguard 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-16", "2026-12-08"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-08 33 → 2026-12-08 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `cbc0a7ede4ac` · [字段定义](../../DATASET.md)*
