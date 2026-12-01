# Anandharajan/citeguard

⭐ 5 · Python · MIT · 推送 2026-11-25 · [GitHub](https://github.com/Anandharajan/citeguard) · 个人维护

**研究者用本地 NLI 模型核查 LaTeX 引文是否真实支撑论点**

面向 LaTeX 论文的引文核查工具：解析 .tex 与 .bib，经 Crossref/OpenAlex 解析元数据，用本地 NLI 交叉编码器（nli-deberta-v3-small）逐句比对引文句与被引摘要，输出 supported/contradicted/unsupported 标签与证据句；另检查撤稿、预印本正式版与 BibTeX 元数据错误。提供 CLI、Colab/Codespaces 入口及 MCP server 供 AI 客户端调用，审计日志与文件访问均可本地限定；SciFact 上 macro-F1 0.614，◐ 徽章被定位为阅读提示而非结论。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 NLI 交叉编码器做声明级支撑度判定，支持全离线核查单条声明
- 检查撤稿、预印本升级为正式版与元数据偏差（Crossref/OpenAlex 更新记录）
- 提供 MCP server，接入 Claude Desktop/Cursor/VS Code 等 MCP 客户端
- 附 SciFact 基准复现脚本与实验性 TRACE-NLI 定量筛查报告

## 适用场景

- 投稿前检查每条引文是否真的支撑所在句子
- 排查 LLM 辅助写作引入的虚假支撑引用
- 检测引用的预印本是否已有正式发表版本或被撤稿

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: **Does the paper you cite actually say what you claim it says?** CiteGuard checks every `\cite` in your
> L71: 3. **Claim support:** split the cited abstract into sentences and score each against the citing sentence with a loc

## 星数曲线

```mermaid
xychart-beta
    title "Anandharajan/citeguard 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-01"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-11-30 5 → 2026-12-01 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `9b50034cffa4` · [字段定义](../../DATASET.md)*
