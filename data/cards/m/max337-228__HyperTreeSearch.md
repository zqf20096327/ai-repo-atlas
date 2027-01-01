# max337-228/HyperTreeSearch

⭐ 12 · HTML · MIT · 推送 2026-12-29 · [GitHub](https://github.com/max337-228/HyperTreeSearch) · [官网](https://max337-228.github.io/HyperTreeSearch/) · 个人维护

**用双曲几何压缩 RAG 向量索引的中间件与 SDK**

该项目将 RAG 系统中的稠密 embedding 矩阵投影到 Poincaré 球（双曲空间），宣称在 D=8 维下实现约 48 倍压缩并保留层次结构。以中间件形式包装任意预训练文本编码器（无需重训基础模型），提供目录/Markdown 标题/Python AST/CSV-JSON 多源解析、.htree 二进制索引序列化、LLM 上下文格式化与 Function Calling JSON schema。含双语 Gradio 演示、统计基准脚本与 pytest 测试，并向 geoopt 上游提交 PR。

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

## 能力要点

- 将 embedding 矩阵投影到 Poincaré 球，384D→8D 实现 48x 压缩
- 多源树构建解析器：目录、Markdown 标题、Python AST、CSV/JSON 表
- 包装任意预训练编码器（MiniLM、OpenAI、GigaChat 等）无需重训
- 提供 .htree 序列化、LLM 上下文与 Tool JSON schema 输出

## 适用场景

- 为代码库/文档构建低内存占用的层次化检索索引
- 在内存受限环境下运行 RAG 管线
- 复现双曲几何 vs 欧氏空间的检索基准实验

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L17: * **Drop-in Middleware:** Wraps around any pretrained text encoder (MiniLM, OpenAI, GigaChat, etc.) without retrain
> L19: * **Production SDK:** Supports binary index serialization (`.htree`), LLM context formatting, and Function Calling 
> L56: * **Drop-in Replacement in LocalGPT (max337-228/localGPT):** Replaced the heavy `LanceDB` / `PyMuPDF` ephemeral ind

## 星数曲线

```mermaid
xychart-beta
    title "max337-228/HyperTreeSearch 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 11 --> 13
    line [12, 12]
```

2026-12-30 12 → 2027-01-01 12（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `c04e8527fd64` · [字段定义](../../DATASET.md)*
