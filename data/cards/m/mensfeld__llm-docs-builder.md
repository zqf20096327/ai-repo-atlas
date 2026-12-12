# mensfeld/llm-docs-builder

⭐ 96 · Ruby · MIT · 推送 2026-12-11 · [GitHub](https://github.com/mensfeld/llm-docs-builder) · 个人维护

**为 LLM/RAG 优化 markdown 文档并生成 llms.txt 的工具**

以 Ruby gem 与 Docker 镜像分发的 CLI 工具：将 markdown/HTML 文档转换为面向 LLM 的精简版本，提供 HTML 转表格/代码块的 markdown、链接展开为绝对 URL、去除 frontmatter/徽章/注释等压缩选项（自称 token 降幅 67-95%）、标题层级归一化以保留 RAG 检索上下文；可生成带 token 数、时间戳、优先级元数据的 llms.txt 索引，并给出 Apache/Nginx 按 AI 爬虫 UA 返回优化版本的配置示例。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 提供 compare/transform/bulk-transform/generate 四类命令
- 标题层级归一化使切块后的文档段保留完整上下文
- 生成符合 llms.txt 规范的多分区索引，含 token 数/时间戳/优先级元数据
- 支持 YAML 配置文件与 CI/CD（GitHub Actions）集成示例

## 适用场景

- 为 LLM 爬虫提供站点文档的精简版本以节省上下文窗口
- 为 RAG 知识库预处理文档并生成索引
- 度量当前文档页发送给 AI 时的 token 浪费

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L10: llm-docs-builder transforms markdown documentation to be AI-friendly and generates llms.txt files. It normalizes li
> L66: gem install llm-docs-builder
> L126: llm-docs-builder compare [options]        # Measure token savings

## 星数曲线

```mermaid
xychart-beta
    title "mensfeld/llm-docs-builder 星数(近 3 点)"
    x-axis ["2026-11-13", "2026-12-10", "2026-12-12"]
    y-axis "stars" 94 --> 97
    line [95, 96, 96]
```

2026-11-13 95 → 2026-12-12 96（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e50f8fa3ef34` · [字段定义](../../DATASET.md)*
