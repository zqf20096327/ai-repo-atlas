# videogames-ai/videogames-ai

⭐ 42 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/videogames-ai/videogames-ai) · [官网](https://www.videogames.ai) · 个人维护

**在复古游戏上训练与对战 AI 智能体的本地研究 SDK**

提供 vgsai CLI 与 videogames_ai Python 模块：用户编写私有 Python agent，在本地研究环境中与自己的 agent 对战并基准测试。每个游戏仓库自带 runner、观察与模板工程，通过 vgsai link 关联本地游戏 checkout；无需账号、发布或上传。支持无 ROM/模拟器/ML 框架的合成观察测试，完整对局需自备 Genesis ROM 与 stable-retro 环境。基准报告采用固定种子与换边机制，结果标记 verification="local"，本地报告不能证明产生方法。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- vgsai CLI 提供游戏发现、agent 初始化、基准测试与人机对战命令
- 合成观察模式无需 ROM、模拟器或 ML 框架即可运行测试
- 基准测试支持固定种子、换边成对与 headless 录制，输出 JSON 报告
- Python API 与 CLI 均可访问本地游戏注册与对局结果

## 适用场景

- 为 NHL94 等复古游戏编写自己的 RL agent 并本地训练调参
- 在固定种子设置下对比不同 agent 方法的对局表现
- 本地录制完整主客场对局回放并生成 JSON 报告

## 场景标签

`模型评测` `强化学习` · 领域:评测与运维

## 证据(README 行号)

> L3: Write a private Python agent, play against it and benchmark it in a local research environment. The `videogames-ai` 
> L31: These steps work without a ROM, emulator or ML framework. Discovery reads the manifest. `init` copies only the file

## 星数曲线

```mermaid
xychart-beta
    title "videogames-ai/videogames-ai 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-22"]
    y-axis "stars" 41 --> 43
    line [42, 42]
```

2026-12-20 42 → 2026-12-22 42（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `bd964ffedd31` · [字段定义](../../DATASET.md)*
