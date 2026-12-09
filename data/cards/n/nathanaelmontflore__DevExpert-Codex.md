# nathanaelmontflore/DevExpert-Codex

⭐ 3 · PowerShell · MIT · 推送 2026-12-04 · [GitHub](https://github.com/nathanaelmontflore/DevExpert-Codex) · 个人维护

**为 OpenAI Codex 配置 12 个专业 agent 的安装与工作流方案**

非官方的 OpenAI Codex 配置包：内置 12 个专业角色（架构、评审、安全、测试、数据库等）与 devexpert-plus 配置档，通过 PowerShell 脚本审计、预览、安装到全局 AGENTS.md，并备份已有配置、保留原 config.toml。按 FAST/STANDARD/EXPERT/CRITICAL 四档限定委派上限，指导上下文选择与按任务匹配验证。要求已有 Codex 可执行文件与相应 GPT 模型访问权限；指南正文为法语。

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

- 12 个专业 agent 角色，含模型与 effort 级别分配
- 四档工作流（FAST/STANDARD/EXPERT/CRITICAL）限制每任务委派数量
- 安装器默认预览、备份已有指令、卸载可还原
- 支持 Windows Codex Desktop 运行时自动检测与 -CodexPath 指定

## 适用场景

- 为已有 OpenAI Codex 环境批量配置专业子 agent
- 在高风险代码改动中引入独立评审环节
- 按任务风险等级控制委派深度与开销

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: DevExpert-Codex is an independent, unofficial configuration for OpenAI Codex. It packages the DevExpert V1.1 Plus gu
> L10: - An existing Codex executable with native custom agents, named configuration profiles and the current `[agents]` s

## 星数曲线

```mermaid
xychart-beta
    title "nathanaelmontflore/DevExpert-Codex 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-09"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-09 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `ca7c97f2e615` · [字段定义](../../DATASET.md)*
