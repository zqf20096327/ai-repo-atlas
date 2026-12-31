# toon-format/toon

⭐ 25,795 · TypeScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/toon-format/toon) · [官网](https://toonformat.dev) · 个人维护

**面向 LLM 提示的 JSON 紧凑序列化格式及 TypeScript SDK/CLI**

TOON 定义了一种 JSON 数据模型的紧凑编码格式：结合 YAML 式缩进结构与 CSV 式表格形式，面向统一对象数据减少 token 占用，同时通过声明行数与字段列表提供结构校验能力。项目提供 TypeScript SDK、CLI 工具与跨格式基准测试。定位为程序中用 JSON、送入 LLM 时编码为 TOON 的无损转换层。README 明确指出对深度嵌套或非统一数据，JSON 可能更省 token；格式规范仍在演进中，欢迎社区贡献。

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

## 动量与使用信号

- 维护:`active` — 距上次 push 9.0 天,年发版 32,47 位贡献者
- 涨星:近 1 天 **+2**(自 20261016 起算)
- 安装:npm 包 `@toon-format/cli` 月下载 95,244
- 平台:— · 协议:MCP

## 能力要点

- JSON 无损往返编码，四种形式（inline/tabular/keyed tabular/list）自动选择
- [N] 行数与 {fields} 字段声明可检测截断或畸形输出
- 提供 npx CLI 直接转换并输出 token 节省统计
- 244 个检索问题、4 个模型的跨格式准确率基准测试

## 适用场景

- 把结构化数据编码进 LLM 提示词以减少 token 开销
- 需要 LLM 可靠解析与校验的表格型数据传输
- 评估不同序列化格式在模型检索准确率上的表现

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L11: **Token-Oriented Object Notation** is a compact, human-readable encoding of the JSON data model that minimizes toke
> L15: Think of it as a translation layer: use JSON programmatically, and encode it as TOON for LLM input – a drop-in, los
> L90: - 🌐 **Multi-Language Ecosystem:** Official implementations, plus dozens of community ports, all targeting one spec 

## 星数曲线

```mermaid
xychart-beta
    title "toon-format/toon 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 25665 --> 25806
    line [25676, 25684, 25687, 25685, 25686, 25696, 25704, 25706, 25709, 25710, 25712, 25717, 25723, 25732, 25738, 25735, 25740, 25743, 25744, 25766, 25770, 25774, 25775, 25785, 25795]
```

2026-12-02 25,676 → 2026-12-31 25,795（+119）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7444e2e1c38e` · [字段定义](../../DATASET.md)*
