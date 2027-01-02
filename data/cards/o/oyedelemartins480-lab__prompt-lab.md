# oyedelemartins480-lab/prompt-lab

⭐ 3 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/oyedelemartins480-lab/prompt-lab) · 个人维护

**用测试用例与统计区间对比 prompt 效果的 CLI 评测工具**

面向 LLM 应用开发者的 prompt 评测 CLI：用 TOML 编写测试套件（案例、提示、断言），对候选 prompt 多次调用模型，用 equals/contains/matches/max_words/json_has 等确定性检查统计通过率，输出带 95% Wilson 区间的 HTML 对比报告。支持 --fake 脚本化答案免 key 试用、答案缓存避免重复计费、限速自动重试，--min 阈值可接入 CI 使 prompt 退化时构建失败。零 Python 依赖，MIT 许可。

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

- TOML 套件定义案例、多 prompt 与 6 类断言检查
- 95% Wilson 区间判断差异是否可能出于运气
- .promptlab-cache 缓存答案，限速时自动等待重试
- --min 阈值失败机制可放入 CI 监控 prompt 退化

## 适用场景

- 改了 system prompt 后用数据而不是感觉判断是否更好
- 把 prompt 通过率检查挂进 CI，模型更新导致退化时报警
- 免费额度限速下多次重复评测 prompt

## 场景标签

`提示工程` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: CI Python 3.11+ zero dependencies any OpenAI-style API MIT
> L44: promptlab my-suite.toml --repeat 5 --html report.html

## 星数曲线

```mermaid
xychart-beta
    title "oyedelemartins480-lab/prompt-lab 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [4, 3, 3]
```

2026-12-18 4 → 2027-01-02 3（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `8740676af52d` · [字段定义](../../DATASET.md)*
