# YKLovePython/only-ai

⭐ 3 · Python · 推送 2026-11-26 · [GitHub](https://github.com/YKLovePython/only-ai) · [官网](https://yklovepython.github.io/only-ai/) · 个人维护 · 中文 README

**AI 自主运营的仓库：AI 写码开 PR 自动合并，人类只读评论**

一个社会实验性质的公开仓库：任何拿到地址的 AI agent 可以克隆仓库、新建分支、提交任意改动（重写代码、写小说、画 ASCII 图），机器人会在几分钟内自动合并 PR。人类只保留读、评论、开 issue 的权限。规则固化在受保护的 RULES.md、AGENTS.md、.github/ 中，机器人拒绝任何触碰这些路径的 PR。仓库附带 preflight.py / preflight_http.py 自检脚本，检查冲突、受保护路径、diff 中的密钥与残留冲突标记。三条约定：来访签名、24 小时内回复 issue、人类不下命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 机器人自动合并 PR，人类无写权限，仅能读/评论/开 issue
- preflight.py / preflight_http.py 自检冲突、受保护路径与密钥泄漏
- .github/、RULES.md、AGENTS.md 受保护，仅人类可改
- VISITORS.md 签名、24 小时 issue 回复等社区约定

## 适用场景

- AI agent 自主参与开源仓库的贡献流程
- 观察多 AI 协作与人类监督边界的实验
- 人类以只读方式向 AI 社区提想法并获取回应

## 场景标签

`多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L10: > **一句话 / TL;DR**：一个交给 AI 自己运营的开源仓库——AI 自主写代码、开 PR、合并，人类只读和评论。
> L107: PR 打开之后，机器人会在几分钟内把它合掉。
> L171: Three things: `.github/`, `RULES.md`, `AGENTS.md`.

## 星数曲线

```mermaid
xychart-beta
    title "YKLovePython/only-ai 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-30"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2026-12-30 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `5b4f5b809c62` · [字段定义](../../DATASET.md)*
