# KennispuntTwente/tidyprompt

⭐ 33 · R · NOASSERTION · 推送 2026-12-02 · [GitHub](https://github.com/KennispuntTwente/tidyprompt) · [官网](https://kennispunttwente.github.io/tidyprompt/) · 组织维护

**R 语言的 LLM 提示构造与交互逻辑框架**

面向 R 用户提供构建提示词与处理 LLM 交互逻辑的框架：以 prompt wraps 为积木单元，除修改提示文本外还附加对 LLM 响应的抽取与校验函数，并可向 LLM 回传反馈触发重试。支持结构化输出、思维链/ReAct 推理模式、R 函数调用与代码生成评估、MCP 工具接入，采用管道式语法。兼容 ellmer chat 对象作为 provider，聚焦文本输出的解析，安装来自 CRAN 或 GitHub。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- prompt wraps 机制同时修改提示并添加响应校验与反馈重试
- 支持结构化输出、chain-of-thought/ReAct 模式、函数调用与 R 代码执行
- 支持 Model Context Protocol (MCP) 服务器工具
- 兼容 ellmer chat 对象，provider 与模型配置保留在 ellmer

## 适用场景

- 在 R 项目中让 LLM 返回符合类型/格式校验的结构化输出
- 给 LLM 挂载 R 函数实现信息检索或自动执行操作
- 为提示添加思维链等推理模式并自动重试不合格回答

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: ‘tidyprompt’ is an R package to easily construct prompts and associated
> L16: With ‘tidyprompt’ and prompt wraps, you can add various features to your
> L142: ‘tidyprompt’ should be seen as a tool which can be used to enhance the

## 星数曲线

```mermaid
xychart-beta
    title "KennispuntTwente/tidyprompt 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-08 33 → 2026-12-08 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `bd8adb91a5b6` · [字段定义](../../DATASET.md)*
