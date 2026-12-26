# microsoft/DocAtlas-Harness

⭐ 44 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/DocAtlas-Harness) · 组织维护 · 中文 README

**面向开发者的长文档多模态问答 Agent 运行框架**

DocAtlas 是微软开源的 model-agnostic agent harness，将 PDF 集合转为可变工作区：agent 通过 search/read/note/review 四个 Skill 检索文档树、按页读取文本与图像、记录带页码出处的发现并在后续步骤复用。提供交互式 TUI、本地 Web UI 与非交互 CLI（docatlas 命令），Skill 遵循 Agent Skills 元数据约定，执行轨迹为 JSON-over-stdio。论文复现需 MinerU 2.5；本地演示用 Docling 预处理。需 Python 3.11–3.13 与 Azure OpenAI 配置，首装约占 5 GB 磁盘。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四个可组合 Skill：search 树导航、read 选择性多模态读取、note 页级证据写入、review 按需召回
- 会话内自改进检索：发现的证据写回文档树，改变后续检索结果
- 每个动作为 JSON-over-stdio Skill 调用，持久化会话状态与结构化 trace
- 附 MMLongBench-Doc 等 14 指标、27 个系统的对比榜单与 arXiv 论文

## 适用场景

- 对多份长 PDF 做多跳问答并要求页码级引用可核查
- 为长文档理解研究复现论文实验或对比 baseline
- 在终端以 TUI 方式与 PDF 集合进行会话式查阅

## 场景标签

`多模态` `文档问答` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5:  An open-source agent harness for evidence-grounded reasoning over long, multimodal documents.
> L30: DocAtlas turns a PDF collection into a mutable workspace. An agent can search
> L145: |🔎 **Inspectable execution**|Every action is a JSON-over-stdio Skill call with persisted session state and a struc

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/DocAtlas-Harness 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-20", "2026-12-22", "2026-12-25", "2026-12-26"]
    y-axis "stars" 36 --> 45
    line [37, 38, 39, 38, 39, 40, 41, 42, 43, 44, 44]
```

2026-11-27 37 → 2026-12-26 44（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f4c0093b5c93` · [字段定义](../../DATASET.md)*
