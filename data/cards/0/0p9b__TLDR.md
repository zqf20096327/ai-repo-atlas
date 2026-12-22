# 0p9b/TLDR

⭐ 23 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/0p9b/TLDR) · [官网](https://0p9b.github.io/TLDR/) · 个人维护

**为 43 个 AI 编码代理注入简洁回复规则的配置工具**

TLDR 通过安装器向已安装的编码代理（Claude Code、Codex、Gemini 等 43 个）写入回复风格规则，使代理按 lite/full/ultra 三档输出简短回答，同时保留代码块、命令、安全警告与用户语言；`/tldr off` 可关闭，配置文件可设默认档位。安装器追加而非替换已有规则文件，提供 dry-run 预览、status/update/uninstall 命令；无 Node 环境时可用 install.sh 粘贴纯提示词。附基准数据：部分模型每回复输出 token 减少 25%-76%，但规则增加约 450 输入 token。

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

- 支持 43 个编码代理，自动检测并逐个配置
- 四档简洁级别（lite/full/ultra/off），按会话生效
- 保留安全警告、代码块与用户语言的完整性约束
- 提供 dry-run、status、update、uninstall 与无 Node 的 install.sh 方案

## 适用场景

- 让编码代理回复更简短、减少不必要的客套文本
- 对多个代理统一配置一致的回复风格
- 用纯提示词方式给任意代理的 system prompt 加简洁规则

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L16: ## Install
> L24: The installer finds the coding agents on your machine and sets up each one. It adds to the rules files you already 
> L43: Four things stay as they are at every level:

## 星数曲线

```mermaid
xychart-beta
    title "0p9b/TLDR 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-12-21", "2026-12-22"]
    y-axis "stars" 21 --> 24
    line [22, 23, 23]
```

2026-11-23 22 → 2026-12-22 23（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8bf860f11e0f` · [字段定义](../../DATASET.md)*
