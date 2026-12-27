# xqnode/ai-project-grill

⭐ 9 · Python · MIT · 推送 2026-12-14 · [GitHub](https://github.com/xqnode/ai-project-grill) · 个人维护 · 中文 README

**面向 AI 应用工程师的简历测谎、代码审计与模拟面试 Skill**

以 Agent Skill（SKILL.md）形式分发，配合仓内零第三方依赖的 Python 静态预检脚本（prescan.py）与离线 HTML 报告渲染器（render_report.py）使用。安装到支持 Agent Skills 的 AI 编程工具后，通过 /project-grill 触发，对本地 AI 项目（可选附带简历）执行简历逐句测谎、8 维工程审计、面试抢救清单、简历改写与双难度 3 层模拟拷打，产物统一写入用户主目录且全程只读目标仓库。无 Python 时降级为只读对话审阅。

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

- 8 维工程审计与确定性静态预检（0 依赖、精确 文件:行号、硬编码密钥自动脱敏）
- 简历逐句测谎与「真实可写 / 暂不可写」两栏改写，不编造指标
- 模拟面试不念文件名行号，口述超出源码实现时亮出源码戳破
- 单文件离线 HTML 报告落盘 ~/.project-grill/，绝不修改目标仓库

## 适用场景

- 面试前对照简历逐句核验项目描述与真实代码的差距
- AI 项目上线前自检工程短板并获取最小补救清单
- 基于自己项目代码进行 L1→L3 模拟面试追问练习

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L12: 面向 AI 应用开发工程师的开源 **Agent Skill（`SKILL.md`）+ 0 依赖 Python 静态预检与报告渲染工具**。指向本地项目代码（可选附带简历），完成**简历逐句测谎、8 维工程审计、面试前 3 天抢救
> L20: > 前置环境：安装到支持 Agent Skills 的 AI 编程工具即可使用；本机安装 **Python 3.10+**（零第三方依赖）后可自动启用确定性静态预检（`prescan.py`）与弹窗 HTML 作战台报告（`ren

## 星数曲线

```mermaid
xychart-beta
    title "xqnode/ai-project-grill 星数(近 4 点)"
    x-axis ["2026-12-13", "2026-12-16", "2026-12-26", "2026-12-27"]
    y-axis "stars" 4 --> 10
    line [5, 8, 9, 9]
```

2026-12-13 5 → 2026-12-27 9（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `041b68d239e5` · [字段定义](../../DATASET.md)*
