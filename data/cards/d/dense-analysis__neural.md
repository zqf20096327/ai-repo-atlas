# dense-analysis/neural

⭐ 505 · Vim Script · MIT · 推送 2026-12-22 · [GitHub](https://github.com/dense-analysis/neural) · 组织维护

**Vim/Neovim 的 AI 代码生成插件：在编辑器内调用 LLM**

Neural 是一个 Neovim/Vim 插件，集成多种机器学习工具，让用户在编辑器内生成文本与代码、用 :NeuralExplain 解释选中的代码或段落，采用异步流式输出。默认数据提供方为 OpenAI API，也可将 provider 的 url 指向兼容 OpenAI API 的本地模型或其他服务器。隐私方面提供对疑似密码/密钥行的脱敏处理，并声明所有输入数据会发送到第三方服务器。支持 Vim 8.0+/Neovim 0.8+，Linux/macOS/Windows 可用，唯一依赖是 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- :Neural 生成文本、:NeuralExplain 解释代码或段落
- 异步流式输出，支持多种机器学习模型
- 可配置 OpenAI 兼容 URL 以接入本地模型
- 对疑似密码/密钥行做脱敏处理

## 适用场景

- 在 Vim/Neovim 中直接让 AI 生成代码或 docstring
- 选中代码段让 AI 解释
- 修正注释的拼写与语法

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L5: A Neovim/Vim coding agent plugin. Neural integrates various machine learning
> L12: * Generate text easily `:Neural write a story`
> L106: You can configure the `url` for an OpenAI provider to run Neural with local

## 星数曲线

```mermaid
xychart-beta
    title "dense-analysis/neural 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 504 --> 506
    line [505, 505]
```

2026-12-30 505 → 2027-01-02 505（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `4e6773d9449f` · [字段定义](../../DATASET.md)*
