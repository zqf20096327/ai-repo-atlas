# dcefferty/OpenGEO

⭐ 283 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/dcefferty/OpenGEO) · [官网](https://dcefferty.github.io/OpenGEO/) · 个人维护

**可复现因果基准：测试页面改动是否提高 AI 答案引用率**

OpenGEO 是生成式引擎优化（GEO/AEO）的开源实验框架：对页面做单一改动，将页面文档固定送入多个 AI 答案引擎（检索恒定），重复提问并测量引用率变化，输出带 95% 区间的因果效应。已发布多轮结果：写明具体答案 +48 点，关键词重复 +3.8 点，填充加长与排版策略接近零效应。提供 `opengeo test` 命令对自有页面运行同款配对实验，附 Claude skill、预注册与结果账本机制，运行器仅用 Python 标准库。仅测量合成阶段，不测量检索是否找到页面。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 配对因果设计：仅改动被测页面，语料、harness 与原始模型响应随结果发布可复现
- 预注册流程与单一结果账本 findings.json，构建时校验防止声明漂移
- `opengeo test` 对自有页面与真实竞品运行实验，支持 --dry-run 估算成本
- 附带 Claude skill 以自然语言发起并解读测试

## 适用场景

- 测试给页面加入具体答案/价格后 AI 引用率是否上升
- 复核关于 GEO 的常见建议是否真的有效
- 对比自有页面与竞品页面在被引擎读取后的引用表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L5: **Most advice on getting cited by AI has never been tested. OpenGEO tests it.** It is an
> L38: **Try one on your own page.** Any of these changes can be tested on your page, against your
> L55: competitors? `opengeo test` runs the same paired, controlled experiment as every published

## 星数曲线

```mermaid
xychart-beta
    title "dcefferty/OpenGEO 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 38 --> 261
    line [56, 69, 97, 173, 201, 243, 243]
```

2026-12-26 56 → 2027-01-02 243（+187）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `2560b5190b76` · [字段定义](../../DATASET.md)*
