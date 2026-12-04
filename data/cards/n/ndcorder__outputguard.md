# ndcorder/outputguard

⭐ 48 · Python · MIT · 推送 2026-11-06 · [GitHub](https://github.com/ndcorder/outputguard) · [官网](https://github.com/ndcorder/outputguard) · 个人维护

**给开发者的 LLM 结构化输出校验、修复与重试库**

面向 AI 应用开发者的 Python 库：对 LLM 返回的结构化输出做 JSON Schema 校验、自动修复与重试提示生成。内置 15 种修复策略，处理 markdown 围栏、尾逗号、截断对象、注释、NaN 等常见 JSON 畸形；支持 JSON、YAML、TOML、Python 字面量及 forced-json-off 自动检测格式；提供 guarded_generate() 重试循环、批量校验、修复报告（置信度/diff）与 CLI。安装时引入 QuickJS-NG 用于 ECMAScript schema 正则。另提供 TypeScript/JavaScript 支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 15 种修复策略处理围栏、尾逗号、截断、注释等畸形输出
- JSON Schema 校验与带错误路径的详细错误报告
- retry_prompt/guarded_generate 带反馈重试循环，返回全部尝试记录
- 支持 JSON/YAML/TOML/Python 字面量/auto/forced-json-off 输入格式与 CLI

## 适用场景

- 解析 LLM 返回的不合规 JSON 并自动修复
- 在 agent 流水线中对模型输出做 schema 校验与重试
- 批量审计生产环境中的模型结构化输出质量

## 场景标签

 · 领域:LLM 基础设施/开发工具

## 证据(README 行号)

> L3: **Stop wrestling with broken LLM structured output.** Validate, repair, and retry — automatically.
> L101: The retry prompt tells the LLM exactly what went wrong — which fields are missing, which types are incorrect, and 
> L234: ```

## 星数曲线

```mermaid
xychart-beta
    title "ndcorder/outputguard 星数(近 3 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-12-04"]
    y-axis "stars" 47 --> 50
    line [49, 48, 48]
```

2026-11-01 49 → 2026-12-04 48（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `8bd16008869e` · [字段定义](../../DATASET.md)*
