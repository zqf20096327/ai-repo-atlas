# Perruer/gorget

⭐ 21 · Python · MIT · 推送 2026-09-25 · [GitHub](https://github.com/Perruer/gorget) · [官网](https://perruer.github.io/gorget/) · 个人维护

**面向 LLM 应用的提示与响应安全扫描库**

位于应用与语言模型之间的安全扫描层：输入扫描器在提示送达模型前检查，输出扫描器在回答送达用户前检查，可做脱敏（如替换电话号码）或按风险分数判无效。覆盖提示注入、PII（含俄罗斯证件号校验）、密钥、毒性等多类扫描器；所有扫描器默认经 ONNX Runtime 在 CPU 运行，无需 PyTorch，支持离线模式。它是 LLM Guard 的延续维护版，保留原 API 并提供兼容包，另带 FastAPI 服务器与多轮对话扫描。模型许可各异，部分默认模型为非商业许可并会输出警告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 输入/输出扫描器：提示注入、PII、密钥、毒性等 16+22 种
- 默认 ONNX Runtime 运行，无需 PyTorch，支持离线模式
- 俄罗斯个人数据识别：INN/SNILS/OGRN 校验和验证
- 多轮对话扫描（OpenAI 格式历史、工具结果、累积风险）与 FastAPI 服务器

## 适用场景

- 在 LLM 应用入口拦截提示注入与敏感信息
- 对模型输出做脱敏与合规检查后再交付用户
- 从 LLM Guard 平滑迁移（兼容包指向同类）
- 以 API 服务形式为多应用集中提供扫描

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L15: Gorget sits between your application and a language model. Input scanners check prompts
> L6:  A maintained continuation of LLM Guard. Runs on CPU without PyTorch.

## 星数曲线

```mermaid
xychart-beta
    title "Perruer/gorget 星数(近 8 点)"
    x-axis ["2026-10-30", "2026-11-06", "2026-12-10", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 6 --> 22
    line [8, 7, 10, 11, 13, 16, 21, 21]
```

2026-10-30 8 → 2027-01-02 21（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `367d6ea04d9b` · [字段定义](../../DATASET.md)*
