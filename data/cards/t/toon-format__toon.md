# toon-format/toon

⭐ 25,770 · TypeScript · MIT · 推送 2026-12-14 · [GitHub](https://github.com/toon-format/toon) · [官网](https://toonformat.dev) · 个人维护

**面向 LLM 提示的 JSON 紧凑序列化格式与 TypeScript SDK**

TOON 定义了一种面向 token 优化的 JSON 数据模型编码格式，用缩进结构和 CSV 式表格形式压缩统一结构数据，支持无损往返转换，并用长度与字段声明帮助 LLM 校验截断或畸形输出。项目提供 TypeScript SDK、CLI 与共享一致性测试套件，并有覆盖 4 个模型、244 个检索问题的 token 与准确率基准。README 明确指出对深度嵌套或非统一结构数据，JSON 可能更高效，纯表格数据 CSV 更小。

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

- JSON 数据模型的无损、确定性往返编码
- 表格形式对统一对象声明字段列表一次、逐行输出
- [N]/{fields} 声明长度与宽度，可检测截断或畸形输出
- 提供 TypeScript SDK、CLI（npx @toon-format/cli）与多语言实现生态

## 适用场景

- 把结构化 JSON 数据编码后送入 LLM 提示以减少 token
- 需要 LLM 解析并校验结构化数据输出可靠性时
- 评估不同序列化格式在自家数据上的 token 与准确率权衡

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Token-Oriented Object Notation** is a compact, human-readable encoding of the JSON data model that minimizes toke
> L15: Think of it as a translation layer: use JSON programmatically, and encode it as TOON for LLM input – a drop-in, los
> L90: - 🌐 **Multi-Language Ecosystem:** Official implementations, plus dozens of community ports, all targeting one spec 

## 星数曲线

```mermaid
xychart-beta
    title "toon-format/toon 星数(近 26 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 25642 --> 25777
    line [25653, 25660, 25662, 25671, 25673, 25671, 25676, 25684, 25687, 25685, 25686, 25696, 25704, 25706, 25709, 25710, 25712, 25717, 25723, 25732, 25738, 25735, 25740, 25743, 25744, 25766]
```

2026-11-25 25,653 → 2026-12-24 25,766（+113）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `918f51b00f45` · [字段定义](../../DATASET.md)*
