# PGTBoos/BabyCoder

⭐ 10 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/PGTBoos/BabyCoder) · 个人维护

**在本地小模型上运行持久代理与 AST 代码编辑代理的 Python 工具箱**

Python 层负责持有文件、记忆、循环与规则，LLM 只做下一步决策；工具调用出错时 Python 回馈提示以保持小模型不脱轨。提供两个代理：Lisa 是持续运行的持久代理，含休眠时对记忆做合并的 dream 机制、markdown 文件形态的记忆库与维基百科查询工具；Coder 通过符号级读取与重写编辑代码，保存前做语法检查，architect 生成 todos、coder 执行，按代理分文件夹沙箱。支持 ≤12GB VRAM 的本地模型，通过 LM Studio 或任何 OpenAI 兼容服务器接入，用环境变量切换服务器与模型，无代码改动。作者自述为实验性个人研究项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Python 编排 LLM 工具调用，小模型出错时自动纠偏
- Lisa 代理：持续运行、休眠记忆合并、markdown 记忆库
- Coder：按符号编辑代码，保存前语法检查，按代理分文件夹沙箱
- 经环境变量指向任意 OpenAI 兼容服务器，无需改代码

## 适用场景

- 在消费级显卡上用小模型跑代码编辑代理
- 研究持续运行代理与空闲期记忆整理机制
- 搭建只有角色与工具授权的极简代理实验

## 场景标签

`Agent 记忆` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L6: A small Python toolbox for running small agents on local hardware. And two very different agents built with it.
> L15: instead of derailing. The LLM's tool calling is orchestrated by Python.
> L19: LM Studio or any OpenAI-compatible server. No agent framework underneath:

## 星数曲线

```mermaid
xychart-beta
    title "PGTBoos/BabyCoder 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 3 --> 11
    line [4, 10, 10]
```

2026-10-18 4 → 2027-01-02 10（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `efb81e94ea1f` · [字段定义](../../DATASET.md)*
