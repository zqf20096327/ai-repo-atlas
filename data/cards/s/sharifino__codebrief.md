# sharifino/codebrief

⭐ 5 · Dart · GPL-3.0 · 推送 2026-12-10 · [GitHub](https://github.com/sharifino/codebrief) · 个人维护

**为开发者打包免密、预算可控的代码库上下文供 AI 聊天使用**

Windows 桌面工具，将仓库整理为无密钥、带精确 token 计数的提示上下文，供粘贴到 ChatGPT、Claude、Gemini 网页聊天，以减少 coding agent 的 token 消耗。机制包括 4 种预设与持久化自定义选择、o200k_base BPE 精确计数、16K-1M 预算规划与 Split Brief 多段导出、本地密钥扫描与脱敏、依赖图与 Git 修改聚焦。仅支持 Windows，需 Flutter SDK 从源码构建或下载安装包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实时交互树与逐文件 token 权重条，支持撤销与按仓库记忆的自定义选择
- o200k_base BPE 精确计数，附 GPT/Gemini/Claude 校准读数
- 本地密钥扫描（TruffleHog 风格），支持 Base64/Unicode 混淆密钥解码与脱敏
- Split Brief 按 2×-4× 或 32K/64K 拆分且不切断文件

## 适用场景

- 向 ChatGPT/Claude 网页聊天粘贴整个仓库架构上下文前过滤敏感文件
- 在 AI 聊天窗口 token 预算内对大型仓库做分批导出
- 只把未提交的 Git 改动及其依赖发给 AI 助手分析

## 场景标签

 · 领域:开发者工具/AI 上下文工程

## 证据(README 行号)

> L5:  A fast Windows desktop instrument that turns messy repositories into surgical, secret-free, token-counted prompts f
> L3:  Stop burning coding-agent quotas. Feed clean, verified codebase context to any AI chat in 2 seconds.

## 星数曲线

```mermaid
xychart-beta
    title "sharifino/codebrief 星数(近 4 点)"
    x-axis ["2026-12-12", "2026-12-13", "2026-12-14", "2026-12-19"]
    y-axis "stars" 2 --> 6
    line [3, 4, 5, 5]
```

2026-12-12 3 → 2026-12-19 5（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `cf0672dca2ef` · [字段定义](../../DATASET.md)*
