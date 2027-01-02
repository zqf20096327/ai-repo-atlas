# kbdevs/font-exploration

⭐ 4 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/kbdevs/font-exploration) · [官网](https://kbdevs.github.io/font-exploration/) · 个人维护

**内置检查规则与模型的字体：输入时标出错误，无 JS**

一组 OpenType 字体文件，利用连字/上下文替换机制在输入时改变字母颜色，从而标出问题文本：钓鱼链接、命令风险、不存在的日期、合同风险条款、AI 提示词中的含糊表达等。多数字体使用词表与规则；Phish Sense、Small Print、Inbox Sans 内置经蒸馏训练的 logistic 回归模型（权重嵌入字体文件）。无 JavaScript、无服务器，全部在字体文件内运行。从 fonts/ 目录下载 TTF/WOFF2 使用；仓库提供 Python 脚本自行构建字体。作者声明仅测试过 Chromium，且英文词表、存在漏检等限制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检测逻辑嵌入字体文件，无 JavaScript、无服务器
- 10 款单功能字体与 4 款多检查组合字体（Inbox Sans/Shell Mono/Contract Sans/Prompt Lint）
- Phish Sense 由 170 万参数神经网络蒸馏为字体内的 logistic 回归模型
- 提供 kit.py/rules.py 等脚本与 npm 测试，支持自建字体

## 适用场景

- 写邮件时标出可疑链接和未填写的占位符
- 终端里识别危险命令与 HTTP 错误
- 审查合同中的单向条款
- 检查 AI 提示词中的含糊与矛盾表述

## 场景标签

 · 领域:字体/输入辅助工具

## 证据(README 行号)

> L3: These fonts read what you type and point out problems: scam links, card typos, dates that don't exist, `{first_name}
> L34: ## Fonts with a trained model inside
> L105: Fonts can swap one letter shape for another depending on the letters around it. That's how "fi" becomes a single s

## 星数曲线

```mermaid
xychart-beta
    title "kbdevs/font-exploration 星数(近 3 点)"
    x-axis ["2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-28 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `c23ac0aac846` · [字段定义](../../DATASET.md)*
