# alnefaf/Lg-pojia-gongyi

⭐ 7 · MIT · 推送 2026-12-05 · [GitHub](https://github.com/alnefaf/Lg-pojia-gongyi) · [官网](https://github.com/alnefaf/Lg-pojia) · 个人维护 · 中文 README

**给 AI 客户端用户一键替换内置系统提示词的 Windows 工具**

Windows 单文件 GUI 工具，面向 DSH / Codex CLI / WorkBuddy 三个 AI 编码客户端，把客户端内置的系统提示词替换为用户自定义版本：改前自动备份（.longshao.bak）、写入按落点逐个适配（如 Codex 的 config.toml model_instructions_file）、支持逐通道或全部还原，并带幂等写入与状态判定。分发不开源，exe 经 QQ 群发放，需卡密或每日群口令激活；含免责声明限定学习研究用途。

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

- 三通道提示词替换，落点经逐客户端核验并支持环境变量跟随
- 改前备份 + 原子替换 + 逐文件还原的事务式写入
- SHA-256 公开校验、授权 RSA-PSS 验签、载荷逐文件校验
- 支持命令行 --status/--activate/--install/--uninstall 排障

## 适用场景

- 想替换 DSH/Codex/WorkBuddy 内置系统提示词观察模型行为差异
- 本机调试提示词后一键还原到官方原版配置
- 统一管理三个 AI 客户端的提示词口径

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: **三个 AI 客户端的内置提示词一键替换：DeepSeek Harness / Codex CLI / WorkBuddy。**
> L117: 你平时用的 AI 客户端（DSH、Codex、WorkBuddy），每次对话时都会在背后塞一段**你自己改不到的「系统提示词」**——用来告诉 AI 它是什么身份、该守什么规矩。
> L119: 这个工具做的事很简单：**把那段提示词，换成你自己的一份**，让你在本地自由调试提示词、观察模型行为差异。

## 星数曲线

```mermaid
xychart-beta
    title "alnefaf/Lg-pojia-gongyi 星数(近 3 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4 --> 8
    line [5, 7, 7]
```

2026-12-06 5 → 2026-12-08 7（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `cccb5f7ea0fa` · [字段定义](../../DATASET.md)*
