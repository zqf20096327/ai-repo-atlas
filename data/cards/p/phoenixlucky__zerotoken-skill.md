# phoenixlucky/zerotoken-skill

⭐ 20 · Python · GPL-3.0 · 推送 2026-12-15 · [GitHub](https://github.com/phoenixlucky/zerotoken-skill) · [官网](https://clawhub.ai/phoenixlucky/zerotoken-skill) · 个人维护 · 中文 README

**给 AI 编程助手的按需读取与验证规则技能，省 token**

ZeroToken 是一套安装到 AI 编程助手上的 SKILL.md 工作规则：按任务类型（问答/局部修改/多文件/日志/重构）规定读取范围与停止搜索条件，按改动影响范围决定验证项，支持用户指定回答详细程度，并带 zt.py 脚本实现跨会话项目标签记忆（7 天有效期、仅限预定义标签）。安装方式为链接安装或 git clone 后放入技能目录。README 说明真实助手的自动触发率与 token 节省幅度尚待对照评测。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按任务类型（A-E）定义读取起点与继续查阅条件
- 跨会话项目标签记忆，7 天有效期，禁存日志与敏感信息
- Windows（PowerShell）与 Linux/macOS（POSIX）环境适配规则
- 首轮评测面向 Codex、Claude Code 和 DeepSeek Harness

## 适用场景

- 排查测试失败时让助手按报错定位而非全文读取
- 审查 Git 差异时只找可能改变行为的改动
- 日志超时分析中区分已确认事实与推测

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: ZeroToken 是一套给 AI 编程助手用的工作规则。比如排查一次测试失败，助手先从报错行找到相关函数和测试。如果问题涉及公共接口，就继续检查调用方。如果证据已经够用，就停止搜索，着手修复和验证。
> L76: 首轮评测面向 **Codex、Claude Code 和 DeepSeek Harness**。CI 在 Windows、Linux 和 macOS 上检查脚本、编码、文档和打包清单。真实助手的自动触发率、任务成功率和 token

## 星数曲线

```mermaid
xychart-beta
    title "phoenixlucky/zerotoken-skill 星数(近 3 点)"
    x-axis ["2026-11-24", "2026-12-03", "2026-12-23"]
    y-axis "stars" 19 --> 22
    line [21, 20, 20]
```

2026-11-24 21 → 2026-12-23 20（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ab3a990110e6` · [字段定义](../../DATASET.md)*
