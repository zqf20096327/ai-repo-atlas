# trishan9/HelloWorld

⭐ 12 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/trishan9/HelloWorld) · [官网](https://helloworld.innoxlabs.ai/) · 组织维护

**为本地小模型提升代码生成质量的投票运行层**

面向本地运行的小型语言模型的代码生成辅助工具：让模型写出多个候选程序，在无网络沙箱容器中运行验证，按多数一致原则保留可信答案，并提供 OpenAI 兼容端点供编辑器/聊天应用接入。支持 Ollama、LM Studio、llama.cpp、vLLM 后端，附带 126 张经运行验证的知识卡片、MCP 服务器、Claude Code 插件，以及用投票结果训练的自有 1.5B 模型 wag-kodr。代价是多倍 token 消耗，需 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多答案投票机制：生成多个程序、沙箱运行、取多数一致结果
- OpenAI 兼容端点，应用改地址即可接入本地模型
- 126 张经沙箱验证的算法/语言知识卡片，含 tune 命令按模型筛选
- 自带 1.5B 编码模型 wag-kodr，权重与训练脚本开源

## 适用场景

- 让本地小模型在编辑器里产出更可靠的代码
- 通过 MCP 把投票式代码生成接入 Claude Code/Cursor 等工具
- 离线环境下做代码生成而不依赖云服务

## 场景标签

`代码生成` `编码 Agent` `推理引擎` · 领域:编码与开发

## 证据(README 行号)

> L33: - **It fits what you already use.** Point your app at HelloWorld instead of Ollama, LM Studio, llama.cpp or vLLM. N
> L86: |**Editor or chat app**|Run `helloworld serve --check --vote`, then change the app's model address to `http://127.0

## 星数曲线

```mermaid
xychart-beta
    title "trishan9/HelloWorld 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-28 12 → 2026-12-31 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `e5d2bce5fbb9` · [字段定义](../../DATASET.md)*
