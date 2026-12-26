# sealambda/unit-text

⭐ 43 · Python · AGPL-3.0 · 推送 2026-12-19 · [GitHub](https://github.com/sealambda/unit-text) · [官网](https://unittext.com) · 个人维护

**给开发者的英文写作“单元测试”CLI：LLM 审阅并迭代稿件**

unit-text 把单元测试概念应用到文章写作：用户先通过 ideate 命令定义写作目标与目标读者，生成 unit-text.json 配置；随后运行 unit-text test 对 Markdown 草稿执行测试，由 LLM 给出审阅反馈，用户据此迭代直到全部通过。定位是让 LLM 扮演批评者而非代笔者。以 Python CLI 发行，另提供 FastAPI 服务暴露 /test 端点接受文件上传。运行依赖本地或远程 Ollama 服务；许可证为 AGPLv3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将 LLM 用作稿件批评者而非代写者，测试通过即视为达标
- unit-text ideate 定义写作目标并生成配置文件 unit-text.json
- 提供 FastAPI /test 端点，支持 curl 等方式程序化调用

## 适用场景

- 开发者写技术博客前反复校验草稿是否达到既定目标
- 会议演讲投稿前让 LLM 扮演审稿人迭代文稿
- 通过 API 把稿件测试集成到自己的写作流程中

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L27: `unit-text` applies the concept of unit tests to prose. You are the one writing, the LLM is just your critic.
> L31: Then, you start writing and iterating on your draft. `unit-text` gives you feedback: you run _tests_

## 星数曲线

```mermaid
xychart-beta
    title "sealambda/unit-text 星数(近 2 点)"
    x-axis ["2026-12-20", "2026-12-26"]
    y-axis "stars" 42 --> 44
    line [43, 43]
```

2026-12-20 43 → 2026-12-26 43（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `61d7ac2725e6` · [字段定义](../../DATASET.md)*
