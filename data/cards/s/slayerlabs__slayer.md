# slayerlabs/slayer

⭐ 50 · MIT · 推送 2026-12-10 · [GitHub](https://github.com/slayerlabs/slayer) · [官网](https://slayer.fabryka.ai/) · 组织维护

**波兰语模型实验协议：规范化评测与数据变更决策流程**

面向波兰语大语言模型研究的开放实验规程仓库：提供实验卡片模板与六步流程——命名决策、预设通过阈值、固定权重/数据/评测框架版本进行同条件对照、由 runner 记录请求与判定证据、按既定规则采纳变更、通过队列与 CI 复算发布数字并支持 Reproduced 标记。README 明确仓库目前仅含规则与表单，队列、runner 与表格生成器尚未部署，首个结果尚未发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 六步实验协议：基线设定、阈值预设、同条件对照、证据保存、决策与发布
- runner 记录每次请求的配置、成本、哈希、回答与判定原因
- 结果须由队列完整运行、CI 复算并从记录生成表格
- Reproduced 标记要求按卡片容差独立复现

## 适用场景

- 为波兰语模型训练变更设计可复现的对照实验
- 建立团队内部模型评测与发布规范
- 决定某项数据或训练改动是否值得采纳

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: Otwarte laboratorium polskich modeli językowych. Sprawdzamy, które zmiany w danych i treningu dają poprawę wartą swo
> L18: To początek nowej serii eksperymentów. Repozytorium zawiera zasady i formularz. Kolejka, runner i generator tabel w

## 星数曲线

```mermaid
xychart-beta
    title "slayerlabs/slayer 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-30", "2027-01-02"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-12-04 48 → 2027-01-02 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `c329fa1b6e05` · [字段定义](../../DATASET.md)*
