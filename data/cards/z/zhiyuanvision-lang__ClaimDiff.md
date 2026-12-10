# zhiyuanvision-lang/ClaimDiff

⭐ 5 · JavaScript · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/zhiyuanvision-lang/ClaimDiff) · [官网](https://zhiyuanv.com/claimdiff.html) · 个人维护 · 中文 README

**面向 AI 编程智能体的本地 Git Diff 核对工具**

ClaimDiff 将 AI 编程智能体生成的改动总结与真实 git diff 逐块交叉核对，按功能点聚合并生成可点击的改动导读，自动标记虚报功能点（claimedButNoCode）与未声明改动块（unclassified）。100% 本机解析，不上传源码；提供 VS Code/Cursor 扩展、Claude Code 插件、DeepSeek Harness 插件、Antigravity 扩展及独立 CLI 形式。基础版带 3 天免登录试用，试用期满需一次性买断 Pro 终身版。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 功能点到 Diff 代码块的可点击导读与源码行跳转
- 三重双向校验：虚报、暗改、符号级未声明改动预警
- 100% 本机运行，返回给模型的工具结果仅一句话摘要
- 多形态分发：MCP 服务、IDE 扩展、Claude Code 技能与独立浏览器面板

## 适用场景

- AI 智能体批量改码后核对总结与真实改动是否一致
- 在大量跨文件改动中定位每个功能对应的代码块
- 排查智能体未在总结中声明的顺手改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3:  核对 AI 编程智能体「说做了什么」与「实际改了什么」——把冗长杂乱的 Git Diff 秒变可点击逐项核对的改动导读
> L21: **ClaimDiff 在本地把 AI 的总结与真实的 `git diff` 逐块交叉核对，生成一份「点击功能点 → 直达对应代码改动」的可交互审查导读，并对所有言行不一之处自动亮灯预警：**
> L66: - **源码零上传**：所有代码、Git Diff、`.claimdiff/` 总结与工作区路径 **100% 在本机进程内解析核对**，绝不上传任何云端服务器。

## 星数曲线

```mermaid
xychart-beta
    title "zhiyuanvision-lang/ClaimDiff 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-12-05 5 → 2026-12-10 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `06cf23379b4d` · [字段定义](../../DATASET.md)*
