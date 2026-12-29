# Rudd-O/beanhand

⭐ 12 · Python · GPL-3.0 · 推送 2026-10-23 · [GitHub](https://github.com/Rudd-O/beanhand) · 个人维护

**面向 Beancount 记账用户的收据处理 CLI，用 LLM 自动录入与整理交易**

命令行工具，围绕 Beancount 纯文本账本提供三个子命令：ingest 将扫描/拍照的收据经 LLM 提取后直接生成为交易并归档文件；associate 将已有收据与账本中已有交易自动匹配并挂 document 标签；refine 依据关联单据将交易细化到行项目。需要具备视觉能力的 OpenAI 兼容 LLM 与 API key，可用本地模型保持数据私有；支持交互与批处理模式（--no/--yes），安装方式为 pip 或 Fedora RPM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ingest/associate/refine 三个子命令覆盖收据录入、匹配、细化
- 支持本地 OpenAI 兼容模型（如 Ollama），数据可保持私有
- 批处理模式：--no 仅预演不写文件，--yes 全自动修改
- 收据源支持本地文件夹、Syncthing/Dropbox、WebDAV（如 Nextcloud）

## 适用场景

- 把积压的纸质/扫描收据批量导入 Beancount 账本
- 自动将收据与已有交易关联并归档到对应账户文件夹
- 依据超市小票把粗粒度交易细化到具体消费品类

## 场景标签

 · 领域:个人财务/记账工具

## 证据(README 行号)

> L5: `beanhand` is a command-line computer program that assists you with frequent time-consuming tasks, like creating det
> L39: The LLM processes your receipt to extract transaction details and convert it into a Beancount transaction. `beanhan
> L76: *Access to an AI:* You'll need an OpenAI-compatible LLM (private like Open-WebUI / Ollama or cloud like OpenAI) and

## 星数曲线

```mermaid
xychart-beta
    title "Rudd-O/beanhand 星数(近 4 点)"
    x-axis ["2026-12-18", "2026-12-26", "2026-12-28", "2026-12-29"]
    y-axis "stars" 9 --> 13
    line [10, 11, 12, 12]
```

2026-12-18 10 → 2026-12-29 12（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `dc252dc1dd05` · [字段定义](../../DATASET.md)*
