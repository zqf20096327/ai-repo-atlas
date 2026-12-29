# wenod/openui-lang

⭐ 8 · Rust · MIT · 推送 2026-12-13 · [GitHub](https://github.com/wenod/openui-lang) · [官网](https://docs.rs/openui-lang) · 个人维护

**解析并运行 LLM 生成的 OpenUI Lang 界面描述的 Rust 库**

OpenUI Lang 语言（模型用来描述用户界面的紧凑语言）的 Rust 实现：解析整体或流式分块的程序、求值为组件树、运行状态/表单/查询/动作、合并模型的部分编辑，并对程序做检查给出可操作的提示。它不包含任何 UI，宿主应用（原生应用、游戏引擎、终端、服务端）自行绘制组件并执行返回的 effects。通过上游全部 59/59 与 12/12 一致性用例，被上游官方示例目录收录，但为非官方实现，与 Thesys 无关联。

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

- 解析、流式解析、求值、运行时、编辑合并五合一，零 UI/JS/C 依赖
- 完整通过上游 59/59 程序与 12/12 交互一致性用例，三平台 CI 覆盖
- 针对不可信模型输出设计：嵌套/大小/求值步数硬限制，宿主可拒绝 mutations、@Run 或数据工具
- 每个分块产出有效页面，最终结果与整体解析一致

## 适用场景

- 在 Rust 原生应用或游戏引擎中直接渲染 agent 生成的界面
- 在服务端或终端校验与执行模型写出的 OpenUI Lang 程序
- 为生成式 UI 流程实现宿主沙箱，按白名单放行数据工具

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L9: OpenUI Lang in Rust. OpenUI Lang is the compact language a model writes to describe a user interface. This crate rea
> L17: Generative UI lets a model answer with an interface instead of a wall of text. The reference runtime for OpenUI Lan
> L28: - **Runs** a page: state, forms and their rules, queries, mutations and actions. The runtime never acts by itself. 

## 星数曲线

```mermaid
xychart-beta
    title "wenod/openui-lang 星数(近 3 点)"
    x-axis ["2026-12-14", "2026-12-26", "2026-12-29"]
    y-axis "stars" 6 --> 9
    line [7, 8, 8]
```

2026-12-14 7 → 2026-12-29 8（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `c393abce2e9d` · [字段定义](../../DATASET.md)*
