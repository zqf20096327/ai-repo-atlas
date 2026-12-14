# genlab-1c/prism

⭐ 65 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/genlab-1c/prism) · [官网](http://prism.genlab-1c.ru/) · 组织维护

**1C:Enterprise (BSL) 代码生成的开源可执行 LLM 评测基准**

面向 1C:Enterprise 8 的可执行代码生成基准：从 OpenRouter/GigaChat/YandexGPT 等适配通道获取模型生成的 BSL 代码，按 SMOP 四轴（语法/语义/优化/平台）评估，通过 BSL Language Server 编译检查、隐藏测试执行以及针对合成数据库的 headless-1C 运行来进行验证。包含 35 个任务、174 个测试用例，当前排行榜收录 65 个模型。需要 Docker、Python 3.10+、make 环境运行；支持 --mock 无密钥试运行、成本预算限制、断点恢复以及按模型标签进行技能切片。评估协议为自动评估（L1），专家评估（L2）仍在计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SMOP 四轴评估：语法、语义、优化、平台
- 真实执行验证：OneScript 容器与 headless-1C 对抗合成数据库
- 65 模型排行榜与“任务 × 模型”矩阵，结果可在 prism.genlab-1c.ru 交互浏览
- --mock 无密钥试运行、--max-cost 预算限制、--resume 断点续跑

## 适用场景

- 评估各 LLM 生成 1C 代码的能力再决定选型
- 按标签切片查看模型在查询/日期/元数据等技能上的短板
- 复现基准跑分并将结果提交共享（prism submit）

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5:  Исполняемый бенчмарк генерации кода 1С:Предприятие (BSL) с помощью ИИ.
> L47: - **Адаптеры к API моделей** — OpenRouter (Claude, GPT, Gemini, DeepSeek, Qwen, GLM…),
> L103:  - **L1 (машина)** — автооракулы: код компилируется (BSL Language Server / компилятор 1С),

## 星数曲线

```mermaid
xychart-beta
    title "genlab-1c/prism 星数(近 9 点)"
    x-axis ["2026-11-15", "2026-11-18", "2026-11-27", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14"]
    y-axis "stars" 57 --> 66
    line [58, 59, 60, 61, 62, 63, 64, 65, 65]
```

2026-11-15 58 → 2026-12-14 65（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `19bdc16cdf5d` · [字段定义](../../DATASET.md)*
