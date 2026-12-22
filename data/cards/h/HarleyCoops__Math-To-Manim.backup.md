# HarleyCoops/Math-To-Manim.backup

⭐ 37 · Python · MIT · 推送 2026-10-29 · [GitHub](https://github.com/HarleyCoops/Math-To-Manim.backup) · 个人维护

**把数学/物理问题生成 Manim 可视化讲解动画的工具**

以 MCP 服务器与两条命令行管线的形式，将一个数学或物理问题转化为含教学设计的 Manim 动画讲解：先识别学习者缺口与先修概念，按教学顺序组织内容，再做数学校验、镜头规划、场景生成与渲染修补。Mythos 管线走 Claude CLI 的六 agent 链，Sol 管线走 Codex CLI 的多阶段流程；渲染依赖本地 Manim CE 与 Python 3.10，LaTeX 检查工具为可选项。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 服务器形式接入支持 MCP 的助手（stdio 与 Streamable HTTP 传输）
- Mythos（Claude CLI 六 agent 链）与 Sol（Codex CLI 分阶段）两条独立管线
- 每次运行保留推理过程、场景源码、校验证据与 manifest 工件
- 支持离线演练模式，无需登录即可走完整流程

## 适用场景

- 为学生生成指定难度与先修水平的数学概念动画讲解
- 把研究级数学问题做成带推理过程的可视化短片
- 通过 MCP 助手用自然语言直接请求生成讲解动画

## 场景标签

`编码 Agent` `代码生成` · 领域:编码与开发

## 证据(README 行号)

> L25: > *Math To Manim turns a math or physics question into a carefully reasoned
> L101: Math To Manim turns a math or physics question into a carefully reasoned visual explanation.
> L236: Mythos uses the Claude CLI and a six agent charter chain. It reasons through

## 星数曲线

```mermaid
xychart-beta
    title "HarleyCoops/Math-To-Manim.backup 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 36 --> 38
    line [37, 37]
```

2026-12-21 37 → 2026-12-22 37（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c42b64f40944` · [字段定义](../../DATASET.md)*
