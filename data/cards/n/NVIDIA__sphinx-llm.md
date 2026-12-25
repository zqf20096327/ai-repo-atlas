# NVIDIA/sphinx-llm

⭐ 55 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/NVIDIA/sphinx-llm) · [官网](https://sphinx-llm.readthedocs.io) · 组织维护

**面向 LLM 与 agent 消费文档的 Sphinx 扩展集合**

为 Sphinx 提供两类扩展：其一按 llms.txt v2 标准在构建时生成 Markdown 版页面与 llms.txt 索引（含 llms-full.txt 可选项、append/replace 路径模式、嵌套索引、HTML 发现元数据），使文档可被 LLM 和 agent 检索；其二在构建过程中调用 LLM 动态生成静态内容（如页面的单句描述），明确不提供文档站内交互式聊天服务。经 pip 安装，通过 conf.py 注册扩展并配置。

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

- 按 llms.txt v2 标准生成索引与逐页 Markdown，支持 append/replace/auto 路径模式与嵌套 llms.txt
- 通过 only 指令的 human/agent 受众标签实现面向人类与 agent 的差异化内容
- 可调用 OpenAI 兼容端点在构建时生成页面单句描述
- 生成的 HTML 页面写入 alternate 与 describedby 发现元数据

## 适用场景

- 让项目文档可被 LLM 与 agent 索引和检索
- 在文档构建过程中用 LLM 批量生成静态页面摘要
- 同一份源文档分别面向人类读者与 agent 输出不同内容

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: The `sphinx-llm` package includes a collection of
> L8: - **Enabling LLMs and agents to consume your docs** - Produces additional build
> L12: - **Leveraging LLMs to generate content dynamically during the Sphinx build** -

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/sphinx-llm 星数(近 8 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-06", "2026-12-07", "2026-12-12", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 48 --> 56
    line [49, 50, 51, 52, 53, 54, 55, 55]
```

2026-11-26 49 → 2026-12-25 55（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `b26b32cbf838` · [字段定义](../../DATASET.md)*
