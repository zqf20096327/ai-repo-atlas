# prompt-armor/prompt-armor

⭐ 17 · Python · Apache-2.0 · 推送 2026-11-07 · [GitHub](https://github.com/prompt-armor/prompt-armor) · [官网](https://pypi.org/project/prompt-armor/) · 组织维护

**离线运行的 LLM 提示注入与越狱检测库**

以 Python 库和 CLI 形式提供的提示注入检测器：并行运行 5 个分析层（正则、多语言分类模型、FAISS 相似度检索、结构分析、异常检测），用逻辑回归元分类器融合分数，输出带证据与置信度的判定，无需调用 LLM、可离线运行。附带 MCP Server 供 AI 助手调用，提供 LangChain 回调、FastAPI 中间件、CI/CD 退出码等集成方式。首次运行自动下载约 510MB 模型文件，要求 Python 3.10+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 层并行分析 + 训练式元分类器融合，检测 8 类攻击
- 离线运行，平均延迟约 17ms，无需调用 LLM
- 多语言覆盖（EN/PT/ES/DE/FR 有 CI 语言一致性测试）
- MCP Server 与 Claude Desktop、Cursor 等 MCP 客户端配合使用

## 适用场景

- 在 LLM 应用处理用户输入前检查提示注入
- 将检测嵌入 FastAPI 服务或 LangChain 流程做安全过滤
- 在 CI/CD 中扫描系统提示词目录并失败退出

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L4:  Detect prompt injections, jailbreaks, and attacks in ~17ms. No LLM needed. Runs offline.
> L13: **prompt-armor** runs 5 analysis layers in parallel, fuses their scores via a trained meta-classifier, and tells yo

## 星数曲线

```mermaid
xychart-beta
    title "prompt-armor/prompt-armor 星数(近 4 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-18", "2026-12-27"]
    y-axis "stars" 14 --> 18
    line [15, 16, 17, 17]
```

2026-11-28 15 → 2026-12-27 17（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `959f174f22db` · [字段定义](../../DATASET.md)*
