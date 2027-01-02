# kks0488/vibe-claude

⭐ 29 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/kks0488/vibe-claude) · [官网](http://aionda.blog) · 个人维护

**Claude Code 插件：验证 AI 改动真的可运行并支持撤销**

面向不读代码的 AI 编程用户安装的 Claude Code 插件，通过 hooks 拦截 Claude 的结束尝试：若改动后未运行测试/构建/程序则将其退回重测，并输出一行摘要区分已验证与未验证。每次请求及风险命令前在项目外私有 git 存储备份，可用 undo 恢复；若安装 Codex CLI 可由第二模型只读审查改动（每请求至多两轮）。主体为单文件标准库 Python 脚本，需 Claude Code、python3 3.8+ 与 git，Windows 未测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- proof gate：改动后未验证则退回 Claude 重测，忽略回复文字与管道隐藏的结果
- 请求级快照与 undo 回滚，私有 git 存储在项目之外防 git clean
- 可选 Codex CLI 只读二次审查与 asyncRewake 唤醒修复
- 危险操作守卫：拒绝删除测试断言、写入密钥、不存在的包名等

## 适用场景

- 不读代码也想知道 Claude 的改动是否真的通过测试
- AI 改坏文件后用 undo 一句话恢复
- 用 Codex 作为第二意见审查 Claude 的改动

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L7:  A Claude Code plugin for people who build with AI but don't read code.
> L22: ## Install
> L31: Claude Code, `python3`, and `git` are required. Codex is optional.

## 星数曲线

```mermaid
xychart-beta
    title "kks0488/vibe-claude 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 28 --> 30
    line [29, 29]
```

2026-12-04 29 → 2027-01-02 29（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `1cf1af95c492` · [字段定义](../../DATASET.md)*
