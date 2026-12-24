# worldbank/pcn

⭐ 11 · TypeScript · NOASSERTION · 推送 2026-07-07 · [GitHub](https://github.com/worldbank/pcn) · [官网](https://worldbank.github.io/pcn/) · 组织维护

**给 LLM 应用提供数字保真核验的渲染层协议库**

PCN 是一个在渲染层强制数字保真的协议：LLM 输出中的数字以绑定结构化声明的 token 形式发出，验证器按声明策略（精确相等、舍入、别名、容差）逐项核验，仅通过核验的数字标注为已验证，其余默认未验证；验证与生成分离以防止模型自行标注。以 monorepo 形式提供 TypeScript（npm @pcn-js/*）与 Python（PyPI pcn-*）包、跨语言规范、React UI 组件及示例应用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- claim-bound token + 策略化验证（精确/舍入/容差/别名）
- fail-closed：未通过核验的数字默认标注为未验证
- 验证置于渲染器，与生成分离防伪造
- 同规范的多语言实现（TypeScript/Python）与 React 组件

## 适用场景

- 金融报表类 LLM 应用的数字合规展示
- 面向公众的开发数据/统计数字发布
- 科研与医学统计内容的数字核验

## 场景标签

 · 领域:LLM 基础设施/可信性

## 证据(README 行号)

> L15: PCN enforces numeric fidelity by placing verification in the **renderer**, not the model. Under PCN:
> L42: - **TypeScript packages** (`packages/*`) — Published to npm under `@pcn-js/*`
> L48: - **Python packages** (`python/*`) — Published to PyPI under `pcn-*`

## 星数曲线

```mermaid
xychart-beta
    title "worldbank/pcn 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-12-19", "2026-12-24"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-11-29 10 → 2026-12-24 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `c290d3594bf5` · [字段定义](../../DATASET.md)*
