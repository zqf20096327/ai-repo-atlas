# denfry/claude-skills

⭐ 12 · Python · MIT · 推送 2026-12-10 · [GitHub](https://github.com/denfry/claude-skills) · 个人维护

**为 Claude Code 与 claude.ai 提供的 token 效率技能集**

面向 Claude agent 系列表面的技能集合，当前包含 token-efficiency 一个技能：SKILL.md 主体给出七类常驻习惯（推理、行文、代码、工具使用、上下文管理、不减裁红线、发送前自检）；Claude Code 专属的 hooks 层每轮重注入契约、标记冗余工具调用并输出用量报告；附带 A/B 评测脚本对比有无技能时的输出规模，自测数据为在 100% 断言通过率下缩减 18–52%。安装为复制技能目录并可选安装 hook，claude.ai 端以打包上传方式使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SKILL.md 主体 + Claude Code 专属 hooks 层（每轮重注入、冗余调用标记、用量报告）
- A/B eval 脚本可在本机对比有无技能基线
- hooks 以可卸载、幂等方式安装，支持 12+ 语言深度请求检测

## 适用场景

- 在 Claude Code 日常编码与写作中降低输出与上下文增长
- 按官方 skill 格式编写并扩展自己的技能
- 在保留正确性与用户深度要求的前提下压缩响应篇幅

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L7: A collection of skills for Claude Code, claude.ai,
> L25: - **The skill body** (SKILL.md) — seven sections
> L55: ## Installing

## 星数曲线

```mermaid
xychart-beta
    title "denfry/claude-skills 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-17", "2026-12-26"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-06 10 → 2026-12-26 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `ca231cbfc147` · [字段定义](../../DATASET.md)*
