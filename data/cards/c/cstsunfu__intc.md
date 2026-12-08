# cstsunfu/intc

⭐ 28 · C · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/cstsunfu/intc) · 个人维护 · 中文 README

**面向开发者的 Python 智能配置管理与 dataclass 校验工具**

由核心库 intc 与配套 LSP server 组成的 Python 配置管理工具：核心提供模块继承、嵌套、参数引用（$/$$ 路径与全局锚点）、lambda 动态计算、笛卡尔积参数搜索，并可直接作为 dataclass 使用，导出 json schema 与数据校验；intc-lsp 在编辑 json/jsonc/hjson/yaml 配置时提供语义补全、hover 文档、纠错与跳转。安装方式为 pypi 或源码，仅在 Linux/Mac 测试过，Windows 支持可能存在问题；编辑器适配目前覆盖 neovim 与 vscode。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配置文件支持模块继承、嵌套、参数引用与 lambda 动态计算
- 以笛卡尔积形式展开参数 grid search 组合
- 可直接作为 dataclass 使用，生成 json schema 并做数据校验
- 配套 LSP server 提供补全、hover 文档、纠错与 goto definition

## 适用场景

- 深度学习项目中管理 model/optimizer/trainer 等多层嵌套配置
- 实验时批量展开多组超参数组合
- 为大模型约定输入输出格式并校验其返回的 json 数据
- 在 nvim/vscode 中获得配置文件的补全与跳转体验

## 场景标签

 · 领域:开发工具/配置管理

## 证据(README 行号)

> L13: * `intc`: intc的核心功能部分, config manager和dataclass的核心，项目实际运行中只会依赖这一部分
> L31: 除了用于`config`，`intc`还可以直接作为`dataclass`使用，它可以将我们使用`intc`定义的`dataclass`转化为`json schema`用于如`LLM`的数据类型约束，还可以对如`LLM`返回值在内

## 星数曲线

```mermaid
xychart-beta
    title "cstsunfu/intc 星数(近 2 点)"
    x-axis ["2026-12-07", "2026-12-08"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-07 28 → 2026-12-08 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `5fedb76f284e` · [字段定义](../../DATASET.md)*
