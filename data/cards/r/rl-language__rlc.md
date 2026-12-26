# rl-language/rlc

⭐ 63 · Ragel · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/rl-language/rlc) · 个人维护

**面向程序员描述回合制交互系统并训练 RL 智能体的编译型语言**

Rulebook（RLC）是一种面向交互系统的编译型语言：按顺序书写回合步骤，在动作语句处等待输入；游戏客户端或训练循环可查询合法动作并提交下一步。编译器通过 Python 虚拟环境以 pip 安装，CLI 编译运行 .rl 文件；提供游戏接口生成、Python 训练循环对接等训练工具（rl_language 包）。README 未给出具体强化学习算法或示例环境细节，仅指向语言导览与 RL 环境构建文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 编译型语言，动作语句处等待输入并支持合法动作查询
- 提供与 Python 训练循环对接的捆绑训练工具（rl_language）
- pip 安装编译器，Linux/macOS 下 CLI 编译运行
- 支持生成游戏接口供客户端调用

## 适用场景

- 用声明式语言编写回合制游戏规则
- 为强化学习训练构建环境并与 Python 训练循环连接

## 场景标签

`强化学习` · 领域:训练与推理

## 证据(README 行号)

> L3: Rulebook is a compiled language for interactive systems. Write the steps of a turn in order. At each action statemen
> L12: Install the compiler in an active Python virtual environment. For the bundled training tools, use `rl_language` in 

## 星数曲线

```mermaid
xychart-beta
    title "rl-language/rlc 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-15", "2026-12-16", "2026-12-26"]
    y-axis "stars" 61 --> 65
    line [64, 62, 63, 63]
```

2026-11-27 64 → 2026-12-26 63（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `eaf9e4093d3b` · [字段定义](../../DATASET.md)*
